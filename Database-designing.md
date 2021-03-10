# Database designing

## Business layer should be the focus on data in MySQL

### 1.data requirement

 (1) Movie information: Movie name, director, actors and actresses, Movie brief, Language, time, date, price, ticket number, poster, seat numbers, movie categories


 (2) Seat information: Seat categories, seat prices, seat number

 (3) discount information: discount classes

 (4) booking information: movie name, date, time, hall, seat number, price, price after discount, ticket number, the total price, discount class

 (5) booking category: user category, username, password, name, gender

 (6) film category: film category

 (7) VIP information: VIP category, VIP discount, VIP name, VIP ID number, VIP contact

 (8) VIP category: VIP category

 (9) time: time, hall

 (10) hall: hall number

### 2.main table design

（1）films

| key            | meaning         | type       |length| range    |
| -------------- | --------------- | --------------- | ---- | -------- |
| IMDBid(primary)| IMDB id         | varchar(36)     | 36   |          |
| FFilmName      | name            | varchar(30)     | 50   |          |
| FDire          | director        | varchar(30)     | 30   |          |
| Fplayer        | staring         | varchar(200)    | 200  |          |
| FIntro         | brief           | varchar(1000)   | 1000 |          |
| Flanguage      | language        | varchar(10)      | 10   |          |
| FTime          | time（sec）     | BIGINT          | 8    | 2^63-1   |
| FDate          | date            | Date            | 50   |          |
| Fprice         | ticket office   | Float           | 4    | 0-32767  |
| FNum           | planning        | int             | 4    | 0-32767  |
| Fpicurl        | poster url      | varchar(50)     | 50   |          |
| LTIME          | launch time(sec)| int             | 4    | 0-32767  |


​	  

(2) halls

| key    | meaning  | type |length| range    |
| ------ | -------- | ---- | ---- | -------- |
| HID    | number   | int  | 4    | 0-32767  |
| HType  | type     | int  | 4    | 0-32767  |
| HSeats | numbers  | int  | 4    | 0-32767  |

(3) Seats

| key    | meaning  | type |length| range    |
| ----- | ----------| ---- | ---- | -------- |
| SID   | seat ID   | int  | 4    | 0-32767  |
| Stype | seat type | int  | 4    | 0-32767  |
| Shall | location  | int  | 4    | 0-32767  |

（4）User

| key    | meaning  | type |length| range     |
| ------ | ---------------- | -------- | ---- | 
| UID    | user ID          | CHAR(60) | 60   |          
| Utoken | login status     | bool     |      |          

（5）Sell 

| key      | meaning         | type        |length| range    |
| -------- | --------------- | ----------- | ---- | -------- |
| Tid      | ticket id       | BIGINT      | 8    | 2^63-1   |
| TImdb    | movie uuid      | varchar(36) | 36   |          |
| Ttime    | start time(sec) | BIGINT      | 8    | 2^63-1   |
| TSeat    | order seat      | int         | 4    | 0-32767  |
| Tuid     | user ID         | CHAR(60)    | 60   |          |
| Tpay     |pay after discount| FLOAT       | 4    | 0-1000.  |
| Tmethod  | selling way     | int         | 4    | 0-32767  |
| Taccount | discount        | float       | 4    | 0-1      |

