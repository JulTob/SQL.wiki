# 📇 Functions

### 🔴 Average 
```Sql
SELECT AVG(Age) FROM People;
```

### 🟠 Sum
```Sql
SELECT SUM(Age) FROM People;
```


### 🟡 Count
```Sql

SELECT COUNT(*) FROM People;

SELECT COUNT(Age) FROM People;
```


### 🟤 MAX
```Sql
SELECT MAX(Age) FROM People;
```


### 🟢 MIN
```Sql
SELECT MIN(Age) FROM People;
```


### 🔵 Filter
```Sql
SELECT * FROM People
  WHERE Age > 18
    AND Age < 65
```