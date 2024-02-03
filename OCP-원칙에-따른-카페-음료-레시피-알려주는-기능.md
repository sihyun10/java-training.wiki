[코드 참고](https://github.com/sihyun10/java-training/tree/main/src/training/polymorphism)

<img src="https://github.com/sihyun10/java-training/assets/92582664/236cd8dd-bdcb-40fc-b759-172b3dd39654" height="300"/></br>

- ```Worker```(알바생)은 클라이언트이며, ```CafeDrink```인터페이스를 사용한다.
  - 카페음료가 새로 추가되어도 ```CafeDrink```를 이용해 호출하면 레시피를 출력해준다.
  - 즉, 알바생의 입장에선 카페 음료 레시피를 세세히 몰라도 된다.

```java
public class Worker {
    public void made(String drink) {
        CafeDrink cafeDrink = DrinkMenu.menuChoose(drink);
        cafeDrink.recipe();
    }
}
```

- ```CafeDrink```(카페 음료) - **인터페이스**
  - ```Americano```, ```CafeLatte```, ```VanillaLatte```, ```DefaultDrink```클래스가 ```CafeDrink```인터페이스를 구현
  - 각 음료들의 레시피들을 출력해주는 ```recipe()```메서드를 구현하였다.
  - 추가적으로 ```DefaultDrink```클래스 또한 구현해주었다. 없는 음료메뉴를 입력할 수 있기 때문이다.

```java
public interface CafeDrink {
    void recipe();
}
```

**<인터페이스>**
- 순수추상클래스로도 구현할 수 있지만, 현재 ```CafeDrink```에는 추상메서드만 있기때문에, 더 확실한 제약인 인터페이스로 구현하는 것이 좋다.
- 인터페이스에 정의한 메서드들을 자식이 오버라이딩하여 모두 구현해야한다. 안그러면 컴파일 오류 발생한다.

-------

#### ```Americano```, ```CafeLatte```, ```VanillaLatte```, ```DefaultDrink```클래스가 ```CafeDrink```인터페이스를 구현
: 인터페이스를 상속받을때, **```implements```** 키워드 사용한다.

- ```Americano```
```java
public class Americano implements CafeDrink {
    @Override
    public void recipe() {
        System.out.println("아메리카노 레시피");
        System.out.println("에스프레소샷을 뽑는다.");
        System.out.println("얼음을 담고 샷을 부어준다.");
    }
}
```

- ```CafeLatte```
```java
public class CafeLatte implements CafeDrink {
    @Override
    public void recipe() {
        System.out.println("카페라떼 레시피");
        System.out.println("라떼샷을 뽑는다.");
        System.out.println("우유를 넣은 뒤, 샷을 부어준다.");
    }
}
```

- ```VanillaLatte```
```java
public class VanillaLatte implements CafeDrink {
    @Override
    public void recipe() {
        System.out.println("바닐라라떼 레시피");
        System.out.println("라떼샷을 뽑는다.");
        System.out.println("바닐라베이스와 샷을 부어준다.");
    }
}
```

- ```DefaultDrink```
```java
public class DefaultDrink implements CafeDrink {
    @Override
    public void recipe() {
        System.out.println("없는 메뉴입니다.");
    }
}
```
-------------------------------

> Worker(알바생) 클라이언트 코드를 보면   
DrinkMenu 추상 클래스에서 menuChoose()메서드를 불러와 CafeDrink타입의 cafeDrink변수에 값을 담고있다.

```java
public class Worker {
    public void made(String drink) {
        CafeDrink cafeDrink = DrinkMenu.menuChoose(drink);
        cafeDrink.recipe();
    }
}
```

만약, ```worker.made("americano");```를 호출하면 아래와 같이 동작한다.
```java
CafeDrink cafeDrink = new Americano();
cafeDrink.recipe();
```

<img src="https://github.com/sihyun10/java-training/assets/92582664/dea932e7-ff53-415b-9038-c51fbdc1a7ce" height="250"/></br>


```java
public abstract class DrinkMenu {
    public static CafeDrink menuChoose(String menu) {
        switch (menu) {
            case "americano" -> {
                return new Americano();
            }
            case "cafeLatte" -> {
                return new CafeLatte();
            }
            case "vanillaLatte" -> {
                return new VanillaLatte();
            }
            default -> {
                return new DefaultDrink();
            }
        }
    }
}
```

- ```abstract```가 붙은 class는 추상 클래스입니다. 직접 인스턴스를 생성하지 못하도록 막는 기능을 합니다.

> Q. 왜 직접 인스턴스를 생성하지 못하도록 하냐?  
A) ```DrinkMenu```클래스는 입력받은 음료 메뉴를 선택해주어 CafeDrink 타입의 인스턴스를 생성해주는 역할을 하기 때문에, 실제 생성되면 안된다!

> Q. ```menuChoose()```메서드에 **static**을 붙여 정적메서드로 만든 이유는?  
A) ```DrinkMenu drinkMenu = new DrinkMenu();``` 이처럼 불필요한 객체(인스턴스) 생성 없이 바로 ```DrinkMenu.menuChoose``` 클래스명을 통해 호출하기 위해서이다. 

-------------------------------------
### [최종 실행 코드 ```main()```]

```java
import java.util.Scanner;

public class CafeOrderMain {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        Worker worker = new Worker();

        while (true) {
            System.out.print("어떤 음료를 만들까요?");
            String drink = scanner.nextLine();
            if (drink.equals("종료")) {
                System.out.println("프로그램이 종료됩니다.");
                break;
            }

            worker.made(drink);
        }
    }
}
```
#### 실행결과  
```
어떤 음료를 만들까요?americano
아메리카노 레시피
에스프레소샷을 뽑는다.
얼음을 담고 샷을 부어준다.

어떤 음료를 만들까요?cafeLatte
카페라떼 레시피
라떼샷을 뽑는다.
우유를 넣은 뒤, 샷을 부어준다.

어떤 음료를 만들까요?vanillaLatte
바닐라라떼 레시피
라떼샷을 뽑는다.
바닐라베이스와 샷을 부어준다.

어떤 음료를 만들까요?kwid
없는 메뉴입니다.

어떤 음료를 만들까요?종료
프로그램이 종료됩니다.
```
