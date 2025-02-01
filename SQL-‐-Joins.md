Table PhoneCalls

call_id rec_id
1 3
2 1
3 1

Table PhoneInfo
call_id region
1 US
2 EU
3 LA
4 AP

SELECT pc.call_id, pc.rec_id, pi.region
FROM PhoneCalls pc
INNER JOIN PhoneInfo pi
  ON pc.call_id = pi.call_id;
