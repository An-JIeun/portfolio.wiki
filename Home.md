### (1) DML과 DDL

- DML : Data Manipulation Language. 데이터를 조작하는 쿼리
    - SELECT
        
        ```sql
        기본 문장
        SELECT  col_nm FROM table_nm;
        ```
        
        ```sql
        SELECT * FROM table_nm : 해당 테이블에 있는 모든 컬럼, 데이터를 
        ```
        
        ```sql
        SELECT column_nm1, column_nm2 FROM table_nm : 해당 테이블의 특정 컬럼만 모두 추출
        ```
        
        ```sql
        SELECT column_nm FROM table_nm ORDER BY column_nm2 : 해당 테이블의 특정 칼럼(또는 모든 데이터)를 특정 칼럼을 기준으로 정렬함
        ```
        
        ```sql
        다중정렬(2개이상의 컬럼을 기준으로 정렬) 
        SELECT col_nm FROM table_nm 
        ORDER BY column1 desc ,  column2 (column1내림차순, column2 오름차순)
        ```
        
        ```sql
        SELECT column_nm FROM table_nm 
        WHERE 조건문(논리연산자를 이용해 한 개 이상의 조건문 사용 가능): 조건에 해당하는 데이터만 추출
        ```
        
        - 두 칼럼을 기준으로 정렬할 경우, 먼저 적혀있는 컬럼대로 정렬하고 그 다음에 다음 칼럼으로 정렬한다(첫번째 정렬에서 동일한 순위를 부여받은 경우 두 번째 기준을 적용함) 따라서 컬럼의 순서가 매우 중요하다
        
        ```sql
        SELECT DISTINCT column_nm FROM table_nm: 파이썬의 unique와 유사한 기능. 유니크 값만 추출함
        ```
        
        ```sql
        SELECT MIN( column_nm) FROM table_nm : 해당 칼럼에서의 최소값을 구함 - MAX, AVG,SUM 모두 사용 가능
        ```
        
        ```sql
        +) SELECT MIN(column_nm) FROM table_nm AS alies: 해당 값에 별칭 부여 가능
        ```
        
        ```sql
        SELECT COUNT(column_nm) FROM table_nm: 해당 칼럼의 행 개수
        ```
        
        ```sql
        특정 조건을 걸어서 카운팅
        SELECT COUNT (DISTINCT column_nm) FROM table_nm;
        ```
        
        ```sql
        SELECT COUNT(*) FROM table_nm: 전체 레이블 개수
        ```
        
        ```sql
        컬럼 값 하나로 합치기 
        ex: 이름col: '이순신' , 직책col : '장군'
        SELECT CONCAT(col_nm1, col_nm2) FROM table_nm
        -->'이순신 장군'
        ```
        
        - SELECT * FROM table_nm WHERE :
            - WHERE column_nm LIKE:
                - LIKE 'a%': a로 시작하는 모든 데이터를 패치함
                - LIKE '%a': a로 끝나는 모든 데이터를 패치함
                - LIKE '%a%': a가 포함된 모든 데이터를 패치함
                - LIKE 'a%k': a로 시작해서 k로 끝나는 모든 데이터를 패치함
                - LIKE '_a%': a앞에 딱 한글자가 있는 모든 데이터를 패치함
                - NOT LIKE '%a': a로 끝나지 않는 모든 데이터를 패치함
            - WHERE column_nm BETWEEN 2010 and 2020: 2020 : 2010과 2020 사이의 모든 데이터를 패치함 (*주로 연도 계산시에 자주 사용됨)
            - WHERE column_nm IN (1,2,3) : 특정 칼럼의 레이블에 1,2,3 중 해당되는 것이 있는 모든 데이터를 패치함
            - 날짜 추출 :
                - 특정 연도 : WHERE YEAR(column_nm)
                - 특정 월 : WHERE MONTH(column_nm)
                - 특정 일: WHERE DAYOFMONTH(column_nm)
        - SELECT colnm, COUNT(*) FROM table GROUPBY(colnm)  : 해당 컬럼의 유니크값들을 기준으로 값을 묶어(groupby)줌 → COUNT뿐만 아니라 MAX, MIN도 사용 가능함
    - INSERT INTO
        
        ```sql
        INSERT INTO table_nm (column_1, column_2, column_3) VALUES (val1, val2, val3);
        INSERT INTO table_nm VALUES (val1, val2, val3);
        ```
        
    - DELETE
        
        ```sql
        DELTE FROM table_nm WHERE column_nm = n /*해당 컬럼의 레이블이 n이면 삭제*/
        ```
        
    - UPDATE
        
        UPDATE table SET col1 = 'a', col2 = 3 WHERE col3 == 'apple'; (해당 컬럼에서 어떤 데이터 레이블이 특정 값을 갖는 경우 SET대로 수정)
        
    - JOIN
        
        ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7b459c2a-5cd5-4181-9b75-c42ecd3b0239/Untitled.png)
        
        **기본 문장** : 
        
        ```sql
        SELECT table_a.col1, table_a.col2, table_B.col3
        FROM table_a 
        **JOIN table_B ON table_a.FKcol = table_B.FKcol**; 
        ```
        
         * 이때 어느 테이블에서 왔는지 table.col 명으로 넣어야 함. 안그러면 1052error 뜸(모호한 외부키 컬럼 어쩌구) 
        
        - INNER JOIN : 두 테이블 모두에서 존재하는 것만 ; 교집합
        - OUTER JOIN : 두 테이블의 합집합에서 교집합만 뺌 ; mySQL은 지원X
        - FULL OUTER JOIN : mysql은 지원하지않음 → LEFT JOIN 문과 RIGHT JOIN을 UNION 해서 표현 가능
        
        ```sql
        SELECT * FROM table_a LEFT JOIN table_B;
        UNION
        SELECT * FROM table_b RIGHT JOIN table_B;
        ```
        
- DDL :  데이터베이스 자체를 조작하는 쿼리
    - CREATE database : 데이터베이스 생성
    - CREATE table : 테이블 생성
    - ALTER table
        - ALTER table ADD col INT NOT NULL : 공백허용x인 정수 col 컬럼을 table 테이블에 추가하도록 함
        - ALTER table DROP COLUMN col: col 컬럼을 삭제함
        - ALTER table ALTER COLUMN col varchar(3) NOT NULL : col 컬럼의 속성을 변경함
        - ALTER TABLE table_nm RENAME COLUMN col_nm1 TO col_nm2;
    - USE database : 데이터베이스 조작 전, 어떤 데이터 베이스를 사용할 것인지 명세

### +) SQL 구문 실행 순서!!

**FROM -> (JOIN?) - > WHERE -> GROUP BY -> HAVING -> SELECT -> ORDER BY**

즉 alias의 값을 사용하기 위해선 GROUP BY 이후의 조건구문인 **HAVING**을 이용한 쿼리를 사용해야함.

EX> **SELECT COUNT(*) AS cnt FROM notice  GROUP BY col  HAVING cnt >= 5**

EX2: 복합적인 조건으로 이뤄진 경우 → where로 거른 후 group by 시켜서 having으로 총합 수 기준으로 거르기

```sql
select customers.CompanyName, count(*) as NumberOfOrders
from orders
left outer join customers
on orders.CustomerID = [customers.ID](http://customers.id/)
where orders.OrderDate > '1994-12-31'

group by CompanyName
having NumberOfOrders > 10
```

### (2) 데이터 타입

- INT : 정수형
- VARCHAR: string type. 길이를 지정해야함. 여유있게 설정하되, 너무 크게 잡으면 쓸데없는 공간 낭비
- DATE : yyyy-mm-dd
    - y_date_col이 x_date_col 보다 나중인 경우 : WHERE x_date_col <y_date_col;
- BOOLEAN : yes or no / 여부

### (+) 대소문자 변환

- 대문자 변환 : SELECT UPPER (col_nm);
- 소문자 변환 : SELECT LOWER (col_nm);
- 첫글자만 대문자로 : SELECT INITCAP (col_nm);

### (3) SQL 제약조건

CREATE 문에서: 마지막에 **CONSTRAINTS constraints_nm CHECK(조건문)**

ALTER 문에서 : **ADD CHECK(조건문)  또는 ADD CONSTRAINTS constraints_nm CHECK(조건문)**

DELTE 문에서: **DELTE CONSTRAINTS constraints_nm**

- NOT NULL : 공백허용X. 기본키로 둘 경우 사용함.
- UNIQUE: 중복 허용X
- CHECK : 입력되는 값을 **체크**하여 설정된 값 이외의 값이 들어오면 오류 메시지와 함께 명령이 수행되지 못하게 하는 것 → CREATE TABLE table_1 ( id int NOT NULL CHECK(id > 11))
- DEFAULT : 아무것도 입력하지 않아도 설정된 값이 자동으로 부여됨
- CREATE INDEX
- 상위 n개의 데이터만 출력:
    - mySQL: FROM table LIMIT n; → ORDER BY 다음에 와야 함.
    - oracle: FROM table WHERE rownum ≤= n
    

### (4) jupyter(파이썬) 환경에서 SQL 활용

 

**1. mysql 커넥터 임포트**

```python
import mysql.connector
```

**2. 기본설정**

```python
config = {
'user': 'root',
'password': '#####',  # 본인이 설정한 pw - 까먹었으면 삭제하고 재설치ㄱㄱ
'host': 'localhost', # 개인적인 연습용으로 사용할 경우 웬만하면 localhost
'database': 'db_name'
}

db = mysql.connector.connect(**config) # 커넥팅
cursor = db.cursor() # 실제 sql 쿼리문을 실행되게 하는 것

# 잘 설정됐는지 확인해보는 것을 습관화해야한댔다
print(db)
print(cursor) 
```

**3. 쿼리 입력 및 실행**

```python
sql = "sql 쿼리문"
cursor.execute(sql) # 실행
# 모두 패치해오는 경우 -fetchall()
result = cursor.fetchall()

# 결과 하나만 패치해오는 경우 - fetchone()
result = cursor.fetchone()

# 결과출력 
for x in result:
	print (x) # 그냥 무지성으로 result 해도 모두 출력되기는함...
```
