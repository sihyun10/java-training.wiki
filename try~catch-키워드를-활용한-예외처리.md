'**[날짜와 시간 다루기](https://github.com/sihyun10/java-training/wiki/%EB%82%A0%EC%A7%9C%EC%99%80-%EC%8B%9C%EA%B0%84-%EB%8B%A4%EB%A3%A8%EA%B8%B0-(dateTime))**'내용에 이어 사용자가 잘못 입력했을 경우 예외 처리를 해주었습니다.   

<br>

#### 들어가기에 앞서...    

```java
//사용자에게 날짜 입력받기
System.out.print("설정하고자 하는 날짜를 입력해주세요[2024.05.14]: ");
String date = scanner.nextLine();

//사용자에게 1일 포함여부 입력받기
System.out.print("설정 날짜를 1일로 포함하겠습니까?[네/아니오]: ");
String include = scanner.nextLine();
```

사용자에게 두가지 입력을 받는 코드를 작성하였는데,  
잘못 입력하였을때의 예외처리를 해주지 못하였다.  

ex) 날짜 형식을 잘못 입력하게 되면 Exception 예외가 발생하며,  
1일 포함여부도 형식과 맞지않는 것을 입력해도 프로그램이 돌아가는 문제가 발생한다.

--------------------------------------------------

### 1) 날짜형식을 잘못 입력하면   
`DateTimeParseException`예외가 발생한다.

```
설정하고자 하는 날짜를 입력해주세요[2024.05.14]: 20240512
설정 날짜를 1일로 포함하겠습니까?[네/아니오]: 아니오
Exception in thread "main" java.time.format.DateTimeParseException: Text '20240512' could not be parsed at index 0
	at java.base/java.time.format.DateTimeFormatter.parseResolved0(DateTimeFormatter.java:2108)
	at java.base/java.time.format.DateTimeFormatter.parse(DateTimeFormatter.java:2010)
	at java.base/java.time.LocalDate.parse(LocalDate.java:435)
	at training.dateTime.DateCalculator.calculateDday(DateCalculator.java:12)
	at training.dateTime.KakaoDday.main(KakaoDday.java:20)
```

> Q. `DateTimeParseException`예외는 무엇인가?  
날짜 및 시간 문자열을 파싱할 때 **날짜 형식에 맞지 않는 문자열을 사용**하려고 할 때 발생하는 예외이다.   
따라서 잘못된 형식으로 입력이 되었다면 다시 올바른 형식으로 입력할 수 있도록 처리해주어야한다.  

<br>

**[예외 처리 로직]**  

```java
while (true) {
  try {
    System.out.print("설정하고자 하는 날짜를 입력해주세요[2024.05.14]: ");
    String date = scanner.nextLine();
    validateDate(date);
    //...
  } catch (DateTimeParseException e) {
      System.out.println("[ERROR] 올바른 날짜형식으로 입력해주세요.");
  }
}
```

```java
//throws 키워드 : 발생시킨 예외를 메서드 밖으로 던질 때 사용함
private static void validateDate(String date) throws DateTimeParseException {
  DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy.MM.dd");
  LocalDate.parse(date, formatter);
}
```

발생시킨 예외 `DateTimeParseException`을 `validateDate()`메서드 밖으로 던진 후,  
**catch**키워드를 활용해, 예외를 잡아 처리해준다.  

잘못된 날짜형식으로 입력하면 메시지를 남겨주어, 올바른 날짜형식으로 다시 입력받을 수 있게 했다.  

<br>

### 2) 1일 포함여부(네/아니오) 잘못 입력하면  
프로그램이 돌아가게 되는 문제가 발생한다.  
`네,아니오` 둘 중 하나만 입력해야한다고 가정했기에 다른 문자열이나 숫자 등이 입력되게 해서는 안된다.  

```
설정하고자 하는 날짜를 입력해주세요[2024.05.14]: 2024.03.23
설정 날짜를 1일로 포함하겠습니까?[네/아니오]: 12
D+77
```

<br>

**[예외 처리 로직]**    

> Q. `IllegalArgumentException`예외는 무엇인가?  
Java의 표준 예외이며, **인수에 부적절한 값을 넘길 때 던지는 예외**이다.  
따라서 `네,아니오`가 아닌 다른 값이 넘어오게 되면 이 예외를 발생시켰다.  

> (참고) Java 표준 예외를 사용하면 좋은점  
표준 예외를 사용하므로써, 많은 사람들에게 알려진 익숙한 규약을 그대로 따르기 때문에, 가독성이 높아지고 사용하기 쉬워진다.  
또한 예외 클래스를 별도로 만들지 않아도 된다.

```java
while (true) {
  try {
    System.out.print("설정 날짜를 1일로 포함하겠습니까?[네/아니오]: ");
    String include = scanner.nextLine();
    validateIncludeOption(include);
    //...
  } catch (IllegalArgumentException e) {
      System.out.println(e.getMessage());
  }
}
```

```java
// throw 키워드 : 새로운 예외를 발생시키며, new로 생성하고 예외를 발생시켜야한다.
private static void validateIncludeOption(String include) {
  if (!include.equals("네") && !include.equals("아니오")) {
    throw new IllegalArgumentException("[ERROR] '네' 또는 '아니오'로 입력해주세요.");
  }
}
```

따라서 1일 포함여부(네/아니오)를 잘못된 형식으로 입력받게 되면 예외를 발생시키고,  
**catch**키워드를 통해, 올바른 형식으로 입력하도록 메시지 출력 후, 다시 입력받게 하였다.  

----------------------------------------------------

하지만 여기서 불필요한 중복 코드가 작성되어 `KakaoDday클래스`에서 `DateCalculator클래스`로 날짜 입력 검증 메서드를 분리해주었다.  

```java
//날짜 입력 검증 메서드
private static void validateDate(String date) throws DateTimeParseException {
  DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy.MM.dd");
  LocalDate.parse(date, formatter);
}
```

날짜를 입력받은 뒤, 검증하는 메서드가 `DateCalculator`클래스에 작성하게 되면 코드가 줄어든다.  

```java
public static void validateDate(String date) throws DateTimeParseException {
  LocalDate.parse(date, formatter);
}
```

--------------------------------------------------------------

### 최종 코드

**DateCalculator.class**

```java
package training.dateTime;

import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.time.temporal.ChronoUnit;

public class DateCalculator {
    private static final DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy.MM.dd");
    private static final LocalDate nowDate = LocalDate.now();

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

    private static void comingDday(LocalDate setDate) {
        long daysBetween = calculateDaysBetween(nowDate, setDate);
        System.out.println("D-" + daysBetween);
    }

    private static void passDday(LocalDate setDate, String include) {
        long daysBetween = calculateDaysBetween(setDate, nowDate);
        if (include.equals("네")) {
            daysBetween += 1L;
        }

        System.out.println("D+" + daysBetween);
    }

    private static void nowDday(LocalDate setDate, String include) {
        if (include.equals("네")) {
            long daysBetween = calculateDaysBetween(setDate, nowDate) + 1L;
            System.out.println("D+" + daysBetween);
        } else {
            System.out.println("D-DAY");
        }
    }

    private static long calculateDaysBetween(LocalDate startDate, LocalDate endDate) {
        return ChronoUnit.DAYS.between(startDate, endDate);
    }

    //날짜 입력 검증
    public static void validateDate(String date) throws DateTimeParseException {
        LocalDate.parse(date, formatter);
    }
}
```

**KakaoDday.class**

```java
package training.dateTime;

import java.time.format.DateTimeParseException;
import java.util.Scanner;

import static training.dateTime.DateCalculator.*;

public class KakaoDday {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        while (true) {
            try {
                System.out.print("설정하고자 하는 날짜를 입력해주세요[2024.05.14]: ");
                String date = scanner.nextLine();
                validateDate(date);

                System.out.print("설정 날짜를 1일로 포함하겠습니까?[네/아니오]: ");
                String include = scanner.nextLine();
                validateIncludeOption(include);

                calculateDday(date, include);
                break;
            } catch (DateTimeParseException e) {
                System.out.println("[ERROR] 올바른 날짜형식으로 입력해주세요.");
            } catch (IllegalArgumentException e) {
                System.out.println(e.getMessage());
            }
        }
    }

    private static void validateIncludeOption(String include) {
        if (!include.equals("네") && !include.equals("아니오")) {
            throw new IllegalArgumentException("[ERROR] '네' 또는 '아니오'로 입력해주세요.");
        }
    }
}
```

**실행 결과 예시**

```
설정하고자 하는 날짜를 입력해주세요[2024.05.14]: 2024-05-30
[ERROR] 올바른 날짜형식으로 입력해주세요.
설정하고자 하는 날짜를 입력해주세요[2024.05.14]: 2024.05.30
설정 날짜를 1일로 포함하겠습니까?[네/아니오]: 2
[ERROR] '네' 또는 '아니오'로 입력해주세요.
설정하고자 하는 날짜를 입력해주세요[2024.05.14]: 2024.05.30
설정 날짜를 1일로 포함하겠습니까?[네/아니오]: 네
D+11
```

------------------------------------------------------------

### 아쉬운점   

1) 1일 포함여부를 잘못 입력할 경우, 다시 날짜부터 입력하게끔 하였다.       
  날짜는 올바르게 입력했지만, 다시 입력해야하기 때문이다.   
2) 처리가능한 오류, 불가능한 오류를 구분해 잘 처리했는지가 의문이다.      
  처리가능한 오류라 함은 사용자에게 입력받은 값이 옳게 입력받아지지않으면 예외처리를 해주었다.    
  하지만 내가 놓친 부분이 있지않을까? 하며 의문이 생겼다.    
3) 정상, 예외 흐름을 잘 분리한걸까?  
  