```
import { serve } from "https://deno.land/std@0.190.0/http/server.ts";

import { createClient } from "https://esm.sh/@supabase/supabase-js@2.45.0";

const corsHeaders = {

  'Access-Control-Allow-Origin': '*',

  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type'

};

// Helper function to build SEPAY QR URL

function buildSepayQrUrl(amountVND, orderId) {

  const base = 'https://qr.sepay.vn/img';

  const params = new URLSearchParams({

    acc: '100932772494',

    bank: 'MBBank',

    amount: String(Math.round(amountVND)),

    des: orderId

  });

  return `${base}?${params.toString()}`;

}

serve(async (req)=>{

  // Handle CORS preflight requests

  if (req.method === 'OPTIONS') {

    return new Response(null, {

      headers: corsHeaders

    });

  }

  try {

    // Create Supabase client with anon key for user auth

    const supabaseClient = createClient(Deno.env.get('SUPABASE_URL') ?? '', Deno.env.get('SUPABASE_ANON_KEY') ?? '', {

      global: {

        headers: {

          Authorization: req.headers.get('Authorization')

        }

      }

    });

    // Get authenticated user from the request

    const { data: { user }, error: authError } = await supabaseClient.auth.getUser();

    if (authError || !user) {

      console.error('Authentication error:', authError);

      throw new Error('Authentication required. Please log in.');

    }

    // Create service role client for database operations

    const supabaseService = createClient(Deno.env.get('SUPABASE_URL') ?? '', Deno.env.get('SUPABASE_SERVICE_ROLE_KEY') ?? '', {

      auth: {

        persistSession: false

      }

    });

    const body = await req.json();

    if (!body.cart_items || body.cart_items.length === 0) {

      throw new Error('Cart is empty');

    }

    // Calculate total amount

    const totalAmount = body.cart_items.reduce((sum, item)=>sum + item.price_at_add * item.qty, 0);

    console.log(`Creating order for user ${user.id}, total: ${totalAmount}, payment: ${body.payment_method}`);

    // Start transaction - create order first

    const { data: order, error: orderError } = await supabaseService.from('orders').insert({

      user_id: user.id,

      total: Math.round(totalAmount),

      payment_method: body.payment_method,

      payment_status: body.payment_method === 'cod' ? 'pending_cod' : 'unpaid',

      memo: body.memo || `Order for ${body.shipping_address.name}`,

      status: 'pending'

    }).select('*').single();

    if (orderError) {

      console.error('Order creation error:', orderError);

      throw new Error(`Failed to create order: ${orderError.message}`);

    }

    console.log('Order created:', order.id);

    // Create order items

    const orderItems = body.cart_items.map((item)=>({

        order_id: order.id,

        product_id: item.product_id,

        qty: item.qty,

        unit_price: item.price_at_add

      }));

    const { error: itemsError } = await supabaseService.from('order_items').insert(orderItems);

    if (itemsError) {

      console.error('Order items creation error:', itemsError);

      // Rollback order creation

      await supabaseService.from('orders').delete().eq('id', order.id);

      throw new Error(`Failed to create order items: ${itemsError.message}`);

    }

    console.log(`Created ${orderItems.length} order items`);

    // Handle VietQR payment intent

    let vietqrIntent = null;

    if (body.payment_method === 'vietqr') {

      const vietqrData = {

        order_id: order.id,

        bank_bin: '970422',

        account_no: '100932772494',

        account_name: 'GOVAPEMAKER',

        amount: Math.round(totalAmount),

        memo: order.id

      };

      const { data: intent, error: vietqrError } = await supabaseService.from('vietqr_intents').insert(vietqrData).select('*').single();

      if (vietqrError) {

        console.error('VietQR intent creation error:', vietqrError);

      // Continue without VietQR intent, don't fail the order

      } else {

        vietqrIntent = intent;

        console.log('VietQR intent created:', intent.id);

      }

    }

    // Generate SEPAY QR URL for VietQR payments

    const qrUrl = body.payment_method === 'vietqr' ? buildSepayQrUrl(order.total, order.id) : null;

    // Clear user's cart after successful order creation

    try {

      // Get user's active cart

      const { data: cart } = await supabaseService.from('carts').select('id').eq('user_id', user.id).eq('status', 'active').single();

      if (cart) {

        // Clear cart items

        await supabaseService.from('cart_items').delete().eq('cart_id', cart.id);

        // Update cart timestamp

        await supabaseService.from('carts').update({

          updated_at: new Date().toISOString()

        }).eq('id', cart.id);

      }

    } catch (cartError) {

      console.error('Cart clearing error:', cartError);

    // Don't fail the order if cart clearing fails

    }

    const response = {

      success: true,

      order: {

        id: order.id,

        total: order.total,

        payment_method: order.payment_method,

        payment_status: order.payment_status,

        status: order.status,

        created_at: order.created_at

      },

      vietqr_intent: vietqrIntent,

      qr_url: qrUrl

    };

    console.log('Checkout completed successfully:', response);

    return new Response(JSON.stringify(response), {

      headers: {

        ...corsHeaders,

        'Content-Type': 'application/json'

      },

      status: 200

    });

  } catch (error) {

    console.error('Checkout error:', error);

    return new Response(JSON.stringify({

      success: false,

      error: error.message || 'Internal server error'

    }), {

      headers: {

        ...corsHeaders,

        'Content-Type': 'application/json'

      },

      status: 400

    });

  }

});
```