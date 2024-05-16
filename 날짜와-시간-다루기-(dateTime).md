[코드 참고](https://github.com/sihyun10/java-training/tree/main/src/training/dateTime)  
 
카카오톡에는 **디데이**기능이 있다.  
이 디데이 기능을 구현하며, java의 날짜, 시간 라이브러리에 대해 익혀보고자 한다.    

<img src="https://github.com/sihyun10/java-training/assets/92582664/a1d4a31c-e43b-4bb8-a16d-ca35a7bc99ab" with="300" height="500"/>  

위의 그림과 같이 `다가오는 디데이`, `흘러간 날짜를 세주는 디데이` 등이 있다.    

<img src="https://github.com/sihyun10/java-training/assets/92582664/022e9451-6243-4d2f-954a-61c5fae92f90" with="300" height="500"/>    

디데이 추가는 위와 같이 `날짜 선택`, `설정일로부터 1일`(`디데이 날짜를 1일로 포함 여부`) 들을 선택해주어야 한다.     

---------------------------------

### 카카오톡 디데이 기능 구현  

1. 설정하고자 하는 날짜를 입력받는다.  
1-1. `2024.05.31` 형식으로 입력받는다.

2. 오늘 날짜와 설정한 날짜를 **비교**한다.  

3. 설정한 날짜가 오늘 날짜보다 이전이라면 **얼마나 흘렀는지 세주는** 디데이 출력  
  3-1. 설정일로부터 1일 포함이면, 1일 포함해서 디데이 계산  
  3-2. 설정일로부터 1일 포함이 아니라면, 1일 포함 안하고 디데이 계산  
4. 설정한 날짜가 오늘 날짜보다 이후라면 **다가오는 디데이** 출력  
 이때는 1일 포함o or 1일 포함x => 둘다 값이 똑같다.  
 _(원래는 다가오는 디데이가 딱 당일이 되면 1일 포함을 선택했을때, +1이 되며, 선택하지 않으면 D-DAY가 된다. 하지만 이 문제에선 이걸 고려하지 않기로 한다.)_  
 따라서 그냥 디데이를 구해주면 된다.
5. 설정한 날짜가 오늘 날짜와 **같은** 경우  
  5-1. 설정일로부터 1일 포함이면, 1일 포함해서 디데이 계산  
  5-2. 설정일로부터 1일 포함이 아니라면, `D-DAY` 출력

----------------------------------  

### 기능 구현 설명   

#### 1. 파싱  

포맷팅, 파싱이라는 개념이 있다.  

- 포맷팅 : 날짜와 시간 데이터를 원하는 포맷의 문자열로 변경 `Date` -> `String`  
- 파싱 : 문자열을 날짜와 시간 데이터로 변경 `String` -> `Date`  

<br>

```java
System.out.print("설정하고자 하는 날짜를 입력해주세요[2024.05.14]: ");
String date = scanner.nextLine();
```
현재, 사용자에게 **"설정하고자 하는 날짜를 입력해주세요"** 하고 입력을 받았다.  
`String date = scanner.nextLine();` 이처럼 **String 문자열 타입**으로 받았다.  
하지만 시간 계산을 하려면 날짜와 시간 데이터로 변경해주어야한다.  
 
```java
private static final DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy.MM.dd");
```
`LocalDate` 같은 날짜 객체를 원하는 형태의 문자로 변경하려면 `DateTimeFormatter`를 사용하면 된다.  
`.ofPattern()`로 본인이 원하는 포맷을 지정해주면 된다. 


```java
//parse()를 통해, 문자열을 날짜와 시간 데이터로 변경
LocalDate setDate = LocalDate.parse(date, formatter);
```

`LocalDate.parse(input, formatter)`를 사용하면 된다!  
이때 formatter가 필요한 이유는 입력받은 문자열에서 어떤게 년도고 어떤게 월인지 일인지 알아야하기때문에 포맷을 지정해주는것이다.  
이 포맷에 맞춰 년도와 월, 일이 뭔지 알게 되는것이다.  
그럼 이제 parse()를 통해 **문자열**을 **날짜와 시간 데이터**로 변경해준다.

<br>

#### 2. 오늘 날짜와 설정한 날짜를 **비교**한다.   

```java
public static void calculateDday(String date, String include) {
  LocalDate setDate = LocalDate.parse(date, formatter);

  if (nowDate.isBefore(setDate)) {
    comingDday(setDate);
  } else if (nowDate.isAfter(setDate)) {
    passDday(setDate, include);
  } else if (nowDate.isEqual(setDate)) {
    nowDday(setDate, include);
  }
}
```

**<LocalDateTime 비교>**  

- isBefore() : 현재날짜(`nowDate`)가 설정한 날짜(`setDate`)보다 이전이라면 `true`반환  
- isAfter() : 현재날짜(`nowDate`)가 설정한 날짜(`setDate`)보다 이후라면 `true`반환  
- isEqual() : 현재날짜(`nowDate`)가 설정한 날짜(`setDate`)와 같으면 `true`반환  

따라서 **isBefore()** 이 `true`라면 다가오는 디데이 기능(D-)을 호출하면 되고,   
**isAfter()** 가 `true`라면 흘러간 날짜를 세주는 디데이 기능(D+)을 호출하면 된다.   

그렇다면 이제 이 비교를 통해, 해당하는 각 기능들을 호출하면 되는데, 우선 디데이를 계산하는 기능을 만들어야 한다.  

<br>

#### 3. 디데이 계산  

두 날짜 사이의 간격을 구하고 싶을때, `ChronoUnit`을 사용하면 원하는 시간이나 날짜 단위로 쉽게 계산할 수가 있다.  

따라서 현재 이 문제에서는 `DAYS`(일 단위)로 디데이를 구하면 되기 때문에 날짜 단위를 일 단위로 두고, `ChronoUnit`의 메서드인 **between(Temporal, Temporal)** 를 사용해서 두 Temporal 객체 사이의 시간을 ChronoUnit 단위 (DAYS)로 측정하여 반환해준다.

```java
//DAYS 일 단위이기 때문에, ~일 차이인지 측정후 반환해준다.
private static long calculateDaysBetween(LocalDate startDate, LocalDate endDate) {
  return ChronoUnit.DAYS.between(startDate, endDate);
}
```

<br>

#### 4. 다가오는 디데이 기능  

`comingDday`메서드는 디데이 계산을 `calculateDaysBetween(nowDate, setDate)`로 계산해야한다.  
setDate > nowDate 이기 때문이다. 따라서 "D-"로 출력해주면 된다.

```java
private static void comingDday(LocalDate setDate) {
  long daysBetween = calculateDaysBetween(nowDate, setDate);
  System.out.println("D-" + daysBetween);
}
```

#### 5. 흘러간 날짜를 세주는 디데이 기능  

`passDday`메서드는 디데이 계산을 `calculateDaysBetween(setDate, nowDate)`로 계산해주어야 한다.   
setDate < nowDate 이기 때문이다. 따라서 "D+"로 출력해주면 된다.  

```java
private static void passDday(LocalDate setDate, String include) {
  long daysBetween = calculateDaysBetween(setDate, nowDate);
  if (include.equals("네")) {
    daysBetween += 1L; //단위가 long이기에 1L로 단위 맞추기
  }

  System.out.println("D+" + daysBetween);
}
```

여기서 주의점은 `설정일로부터 1일`(`디데이 날짜를 1일로 포함 여부`)가 `네`, `아니오`일때 디데이 값이 달라진다.  
`네`일때, 1일이 추가되어야한다. 설정일이 1일로 포함되기 때문이다.  
`아니오`일때는 날짜 간격 차이를 그대로 출력해주면 된다.  

바로 오늘부터 1일인지 내일부터 1일로 칠껀지 그 차이이다.   

#### 6. D-DAY 기능  

`nowDday`메서드는 설정한 날짜와 현재 날짜가 같은 경우이다.   
하지만 설정한 날짜를 1일로 포함할지, 1일로 포함안할지에 따라 디데이 값이 달라진다.   

1일로 포함한다면 1일 추가.   
1일을 포함하지않는다면 바로 오늘이기때문에 D-DAY 문구를 출력해주면 된다.  


```java
private static void nowDday(LocalDate setDate, String include) {
  if (include.equals("네")) {
    long daysBetween = calculateDaysBetween(setDate, nowDate) + 1L;
    System.out.println("D+" + daysBetween);
  } else {
    System.out.println("D-DAY");
  }
}
```







