# 📌 근태관리&Todo-List
### ☑️ 출/퇴근 등록
- 출/퇴근 버튼을 눌러서 자신의 출/퇴근 시간을 기록한다

### 🖥️ Code
<details>
<summary>AttendController.java</summary>
<div markdown="1">

```java
@GetMapping("/myAttend")
    public ResponseEntity<ResponseTypeAndAttend> getEmpAttend(@RequestParam final String month,@AuthenticationPrincipal CustomUser customUser ){
        long empNo = customUser.getEmployeeCode();

        List<ResponseAttend> responseAttend = attendService.getEmpAttend(empNo,month);
        ResponseAttendType responseAttendType = ResponseAttendType.getAttendTypeCount(responseAttend,empNo);

        ResponseTypeAndAttend responseTypeAndAttend = ResponseTypeAndAttend.of(responseAttend,responseAttendType);

        return ResponseEntity.ok(responseTypeAndAttend);
    }
```

</div>
</details>

<details>
<summary>어쩌고.java</summary>
<div markdown="1">

```java
   .
```

</div>
</details>

<details>
<summary>어쩌고.java</summary>
<div markdown="1">

```java
  .
```

</div>
</details>

### 🎞️ View
<details>
<summary>이미지</summary>
<div markdown="1">

![ abc](https://private-user-images.githubusercontent.com/138549015/291545939-9afca7e4-647b-43b6-98d8-0841c6730d6b.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTEiLCJleHAiOjE3MDI5Nzk1NDksIm5iZiI6MTcwMjk3OTI0OSwicGF0aCI6Ii8xMzg1NDkwMTUvMjkxNTQ1OTM5LTlhZmNhN2U0LTY0N2ItNDNiNi05OGQ4LTA4NDFjNjczMGQ2Yi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBSVdOSllBWDRDU1ZFSDUzQSUyRjIwMjMxMjE5JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDIzMTIxOVQwOTQ3MjlaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1kYjNkNDQyODVmYzMyODU0NzMyOGE2ZjI0OWVjZGIzYWI2ODVjNGRjYThmMmE3Zjc1NDE4NGM4YzgxYjJiOGY3JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.UUF313i9Tp2bwJ-wwV-6tvRbeT4bC6evwHPGKboKG8s)

</div>
</details>

***

### ☑️ 기능 이름
- 기능 설명

### 🖥️ Code
<details>
<summary>어쩌고.java(코드 클래스 이름 쓰기)</summary>
<div markdown="1">

```java
    위에 백틱 3개 옆에 사용언어(소문자) 쓰면됨
<div>
</div>이게 토글 마크업 언어인데 안에 코드 넣을땐 div랑 백틱 사이 한칸씩 띄워줘야함
```

</div>
</details>

### 🎞️ View
<details>
<summary>이미지</summary>
<div markdown="1">

이미지 경로는 캡쳐한 사진을 빈 이슈에 붙여놓고 경로가 생기면 그걸 위키에 붙여넣기
(위키에 바로 사진 붙여넣으면 링크 인식 못함. 사진 경로 위아래로 한칸씩 띄워야함)

</div>
</details>

***

### ☑️ 기능 이름
- 기능 설명

### 🖥️ Code
<details>
<summary>어쩌고.java(코드 클래스 이름 쓰기)</summary>
<div markdown="1">

```java
    위에 백틱 3개 옆에 사용언어(소문자) 쓰면됨
<div>
</div>이게 토글 마크업 언어인데 안에 코드 넣을땐 div랑 백틱 사이 한칸씩 띄워줘야함
```

</div>
</details>


<details>
<summary>어쩌고.java(코드 클래스 이름 쓰기)</summary>
<div markdown="1">

```java
    위에 백틱 3개 옆에 사용언어(소문자) 쓰면됨
<div>
</div>이게 토글 마크업 언어인데 안에 코드 넣을땐 div랑 백틱 사이 한칸씩 띄워줘야함
```


</div>
</details>

### 🎞️ View
<details>
<summary>이미지</summary>
<div markdown="1">

이미지 경로는 캡쳐한 사진을 빈 이슈에 붙여놓고 경로가 생기면 그걸 위키에 붙여넣기
(위키에 바로 사진 붙여넣으면 링크 인식 못함. 사진 경로 위아래로 한칸씩 띄워야함)

</div>
</details>
