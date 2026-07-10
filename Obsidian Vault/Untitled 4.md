```
SELECT number, total_uprice
FROM (
    SELECT 
        number,
        SUM(uprice) AS total_uprice
    FROM log_user
    WHERE number IN (
      '934063744',
      '901847004',
      '909801470',
      '906958774',
      '938604350',
      '901839550',
      '906944853',
      '934071844',
      '938857034',
      '932791637',
      '901840163',
      '931406897',
      '901334061',
      '903926905',
      '902856094'
    )
    GROUP BY number
    
    UNION ALL
    
    SELECT 
        'TOTAL' AS number,
        SUM(uprice) AS total_uprice
    FROM log_user
    WHERE number IN (
      '934063744',
      '901847004',
      '909801470',
      '906958774',
      '938604350',
      '901839550',
      '906944853',
      '934071844',
      '938857034',
      '932791637',
      '901840163',
      '931406897',
      '901334061',
      '903926905',
      '902856094'
    )
) AS result
ORDER BY (number = 'TOTAL'), number;

```