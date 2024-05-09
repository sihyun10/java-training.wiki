[코드 참고](https://github.com/sihyun10/java-training/tree/main/src/training/enum_class)   

<img src="https://github.com/sihyun10/java-training/assets/92582664/19f95709-cca4-42c5-a44f-c3d98e0010c1" height="350"/></br>  

카페 투썸에는 손님의 등급에 따라 혜택이 주어진다.  
등급은 **WHITE**, **BLACK**, **RED** 총 3가지가 있다.  
위 등급에 따라 혜택을 주고자 한다.  
(*이 코드는 실제 투썸 혜택과는 다르다는 점 유의*)   

------------------------------

**enum**을 활용해 `Membership` 등급을 나열해라.  
그럼 이 등급들만 사용할 수 있다. 다른 등급은 사용하지 못한다.   

- WHITE
  - discountPercent: 0
  - benefits: "멤버십 전용 이벤트 참여"
- BLACK
  - discountPercent: 5
  - benefits: "아메리카노 무료 쿠폰"
- RED
  - discountPercent: 10
  - benefits: "기념일 조각 케이크 무료 쿠폰"  

```java
//예시
public enum Membership {
  WHITE, BLACK, RED
}
```

또한 enum은 클래스이므로 메서드를 정의할 수 있다.  
입력받은 멤버십 타입과 enum 상수를 비교해 일치하면 String -> enum 상수로 반환해주는 `findByMembershipType()`,   
할인%로 할인금액을 계산해주는 `calculateDiscount()` 메서드를 정의해준다.   

------------------------

```java
public enum Membership {
    WHITE(0,"멤버십 전용 이벤트 참여"),
    BLACK(5,"아메리카노 무료 쿠폰"),
    RED(10,"기념일 조각 케이크 무료 쿠폰");

    private final int discountPercent;
    private final String benefits;

    Membership(int discountPercent, String benefits) {
        this.discountPercent = discountPercent;
        this.benefits = benefits;
    }

    public static Membership findByMembershipType(String membershipType) {
        for (Membership membership : values()) {
            if (membership.name().equals(membershipType)) {
                return membership;
            }
        }
        return null;
    }

    public int getDiscountPercent() {
        return discountPercent;
    }

    public String getBenefits() {
        return benefits;
    }

    public int calculateDiscount(int price) {
        return price * discountPercent / 100;
    }
}
```

<br>

String -> ENUM으로 변환해줄 때, ENUM에서 제공해주는 메서드를 활용할 수 있다!   
**values()** 는 모든 ENUM 상수를 포함하는 배열을 반환해준다.  
`[WHITE, BLACK, RED]` 이처럼 말이다.  

```java
    public static Membership findByMembershipType(String membershipType) {
        for (Membership membership : values()) {
            if (membership.name().equals(membershipType)) {
                return membership;
            }
        }
        return null;
    }
```

따라서 for문으로 순회하며 입력받은 `membershipType`과 enum 상수를 비교해 일치하면 enum 상수로 변환해주면 되는것이다.  

```java
//main()코드
String membershipType = scanner.nextLine(); //입력받은 String 타입
Membership membership = Membership.findByMembershipType(membershipType.toUpperCase()); // String -> ENUM 변환
```

-------------------------------------

### [최종 실행 코드 ```main()```]  

```java
public class PurchaseMain {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int price = 24000;

        System.out.print("반갑습니다. 멤버 등급을 입력해주세요[WHITE,BLACK,RED]: ");
        String membershipType = scanner.nextLine();
        Membership membership = Membership.findByMembershipType(membershipType.toUpperCase());

        if (membership == null) {
            System.out.println("잘못된 멤버 등급입니다.");
        } else {
            int discountAmount = membership.calculateDiscount(price);
            int discountedPrice = price - discountAmount;
            System.out.println("할인 금액은 " + discountAmount + "원입니다.");
            System.out.println("결제 금액은 " + discountedPrice + "원이며, 혜택은 " + membership.getBenefits() + "입니다.");
        }
    }
}
```  

#### 실행결과  

```
반갑습니다. 멤버 등급을 입력해주세요[WHITE,BLACK,RED]: RED
할인 금액은 2400원입니다.
결제 금액은 21600원이며, 혜택은 기념일 조각 케이크 무료 쿠폰입니다.
```

```
반갑습니다. 멤버 등급을 입력해주세요[WHITE,BLACK,RED]: blue
잘못된 멤버 등급입니다.
```

----------------------------------

#### Q. 왜 ENUM을 사용할까?   

String 타입을 사용해서도 풀 수 있다. 안전하게 미리 정의한 문자열 상수를 사용해 그 상수를 활용하면 된다.  

```java
public class Membership {
  public static final String WHITE = "WHITE";
  public static final String BLACK = "BLACK";
  public static final String RED = "RED";
}
```

하지만 String 타입이다. String 타입은 어떤 문자열이든 입력해도 오류가 없다. 미리 정의한 문자열 상수를 사용 안해도 오류가 없다는 것이다.  

이때, Enum 타입을 사용한다면 어떻게 될까?  

```java
public enum Membership {
  WHITE,BLACK,RED
}
```

Enum 타입을 사용하면 미리 정의된 **WHITE**, **BLACK**, **RED** 만 사용할 수 있다.  
따라서 타입 안정성을 보장해준다.  
내가 정의한거 말고는 다른걸 넣을 수가 없다는 뜻이다!   
(다른 값을 넣으면 컴파일 에러가 발생한다)   
 
그 이유는 아래 코드를 보면 되는데,  
위의 enum으로 작성된 코드가 이렇게 작성되어져 있다고 보면 된다.  

```java
public class Membership {
  public static final Membership WHITE = new Membership();
  public static final Membership BLACK = new Membership();
  public static final Membership RED = new Membership();

  private Membership() {}
}
```

private 생성자여서 다른 곳에서 객체 생성이 불가능하며, static, final 키워드를 통해 딱 하나의 객체 생성을 해서 이 객체만 사용할 수 있다.  
따라서 내가 정의한거 외에 다른걸 사용할 수 없다는 것이다!