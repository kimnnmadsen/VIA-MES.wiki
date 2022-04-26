Følgende Produktionsplan blev lagt inden produktionen blev startet
Der er taget udgangspunkt i den længste operations tid til at definere hvor mange der kan laves inden for en time. Her Operation Min. Time
* Total tid er Antal * Længste opererations tid + 1 Part tid.
* Start tid er Operations Min. Time + Startiden for tidligere ordre så der ikke kommer flere ordre end anlægget kan producere.
* End time er Start tid + Total Tid.

| Ordre | Part | Antal | Longest Operation Time | Part Time | Total Time | Operation Min. Time | Start Time | End Time | 
| ----- | -------------- | -- | ------- | -------- | -------- | -------- | ---------------- | ---------------- |
| 1000 | 10004 BB-Cheapy | 5 | 00:01:00 | 00:02:42 | 00:06:42 | 00:05:00 | 2022-04-19 13:00 | 2022-04-19 13:06 |  
| 1001 | 10001 BB-Super | 5 | 00:01:25 | 00:03:10 | 00:08:50 | 00:07:05 | 2022-04-19 13:05 | 2022-04-19 13:13 | 
| 1002 | 10002 BB-Lefty | 5 | 00:01:20 | 00:02:43 | 00:08:03 | 00:06:40 | 2022-04-19 13:12 | 2022-04-19 13:20 | 
| 1003 | 10003 BB-Righty | 5 | 00:01:20 | 00:02:46 | 00:08:06 | 00:06:40 | 2022-04-19 13:18 | 2022-04-19 13:26 | 
| 1004 | 10001 BB-Super | 5 | 00:01:25 | 00:03:10 | 00:08:50 | 00:07:05 | 2022-04-19 13:25 | 2022-04-19 13:34 | 
| 1005 | 10004 BB-Cheapy | 4 | 00:01:00 | 00:02:42 | 00:05:42 | 00:04:00 | 2022-04-19 13:32 | 2022-04-19 13:38 |
| 1006 | 10005 BR-Custom | 1 | 00:01:25 | 00:03:10 | 00:03:10 | 00:01:25 | 2022-04-19 13:36 | 2022-04-19 13:39 | 
| 1007 | 10004 BB-Cheapy | 10 | 00:01:00 | 00:02:42 | 00:11:42 | 00:10:00 | 2022-04-19 13:37 | 2022-04-19 13:49 |
| 1001 | 10001 BB-Super | 8 | 00:01:25 | 00:03:10 | 00:13:05 | 00:11:20 | 2022-04-19 13:47 | 2022-04-19 14:01 | 
|  |  | 48 |  |  | 01:01:05 |  |  | | 