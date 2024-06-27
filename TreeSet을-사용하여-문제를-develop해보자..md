### TreeSet  

- 이진 탐색 트리(BinarySearchTree)의 성능을 향상시킨 레드-블랙 트리로 구현된다.  
- 데이터 값을 기준으로 정렬한다.
> **🤔 레드-블랙 트리?**  
부모 노드보다 작은 값을 가지면 왼쪽 자식 노드로, 큰 값을 가지면 오른쪽 자식 노드로 배치한다.  
그렇게 배치하다보면 한쪽으로 균형이 쏠리거나 깨지는 경우가 있는데, **레드-블랙 트리**는 **트리의 균형을 지속해서 유지**한다.   

> **😯 데이터 값을 기준으로 정렬한다는 것이 무슨 의미일까?**  
3,2,1 -> 1,2,3 (숫자예시)   
"가나","아몬드","누네띠네" -> "가나","누네띠네","아몬드" (문자열 예시)  
이렇게 데이터들을 값을 기준으로 정렬된다.  

> **LinkedHashSet vs TreeSet**  
> - LinkedHashSet : 데이터 삽입 순서대로 유지
> - TreeSet : 데이터 값을 기준으로 정렬된 순서대로 유지

--------------------------------------------------------------
**[문제 develop]**

`TreeSet`은 데이터 값을 기준으로 정렬하는 특징을 가지고 있다.  
이 특징을 살려 회원이 가입될때, 정렬이 되도록 하자.

회원은 `이름(name)`, `나이(age)`, `아이디(id)` 로 가입이 된다.  
`나이` 순으로 정렬하되, `나이`가 같으면 `이름`을 기준으로 정렬시킨다.   

정렬시킨 후, 지정한 나이 기준으로 ~미만, ~이상 회원을 출력해라.
   
```
10살 미만 회원 출력
Account{name='맹구', age=5, id='boo'}
Account{name='짱구', age=5, id='ShinNohara'}
10살 이상 회원 출력
Account{name='원숭이', age=10, id='monkey'}
Account{name='홍길동', age=12, id='honggildong'}
``` 

-------------------------------------------------------

**[문제 풀이]**  

#### 1) 정렬기준 구현하기  

```java
TreeSet<Account> accountSet = new TreeSet<>();
accountSet.add(new Account("홍길동", 12, "honggildong"));
```

현재 `Account` 객체를 생성해 `TreeSet`에 값을 저장하고 있다.  
하지만 `TreeSet`의 특징인 정렬기준이 있어야하는데 없다. 바로 직접 만든 객체이기 때문에 어떤 기준으로 정렬할지 구현해주어야한다. (숫자나 문자열이 아니기 때문이다)  
바로 `Comparable` 인터페이스를 구현해 정렬 기준을 만들어주면 된다!  

```java
//Comparable 인터페이스 구현
public class Account implements Comparable<Account> {
    //...
    @Override
    public int compareTo(Account account) {
        if (this.age == account.age) {
            return this.name.compareTo(account.name);
        }
        return this.age - account.age;
    }
}
```

나이가 같으면 이름을 기준으로 정렬을 시키고, 다르면 나이를 기준으로 `오름차순`으로 정렬시켰다.  

- 오름차순, 내림차순 정렬

```java
@Override
public int compareTo(Acount acount) {
    return this.age - acount.age; //오름차순
    return (this.age - acount.age) * (-1); //내림차순
}
```  

이제 `main()`코드로 실행시켜보자.   

<br>

#### 2) 전체 회원 데이터 출력하기  
`TreeSet`을 활용하여 위에서 정의한 기준으로 출력해준다.  

```java
import java.util.TreeSet;

public class AccountMain {
    public static void main(String[] args) {
        TreeSet<Account> accountSet = new TreeSet<>();
        accountSet.add(new Account("홍길동", 12, "honggildong"));
        accountSet.add(new Account("홍길동", 12, "honggildong"));
        accountSet.add(new Account("짱구", 5, "ShinNohara"));
        accountSet.add(new Account("맹구", 5, "boo"));
        accountSet.add(new Account("원숭이", 10, "monkey"));

        for (Account account : accountSet) {
            System.out.println(account);
        }
    }
}
```

```
//출력 결과
Account{name='맹구', age=5, id='boo'}
Account{name='짱구', age=5, id='ShinNohara'}
Account{name='원숭이', age=10, id='monkey'}
Account{name='홍길동', age=12, id='honggildong'}
```  

`나이(age)`순으로 오름차순 정렬되는것을 확인할 수 있다.  
`나이`가 같으면 `이름(name)`을 기준으로 잘 정렬되고 있다.  

<br>

#### 3) 지정한 나이 기준으로 ~미만, ~이상 회원을 출력  
#### 3-1) `SortedSet`에 대해..

들어가기에 앞서...  
편리하게 지정한 나이 기준으로 필터링 해주는 기능이 있다.  

바로 `SortedSet`이다. `SortedSet`에서 제공하는 `headSet`, `tailSet`을 사용하면 쉽게 필터링이 된다.    

<img src="https://github.com/sihyun10/java-training/assets/92582664/fc3ba83c-1bd8-4e0f-a9b0-c42bbad17768.jpg" width="700" height="450"/>     



**- `SortedSet` 사용법**    

`SortedSet`이 대소 비교가 가능한 상황을 만들어주어야합니다.  
`Comparable`인터페이스를 구현하고 있는 클래스(`Accout`)의 객체를 원소로 사용하면 됩니다.    

**- headSet, tailSet, subSet [범위접근]**  

- `headSet()` 메서드   
  - 가장 작은 원소부터 특정 값까지 범위 접근  
  - 인자로 넘기는 값과 동일한 원소는 빼고 반환 (exclusive)  

- `tailSet()` 메서드  
  - 특정 값부터 가장 큰 원소까지 범위 접근  
  - 인자로 넘기는 값과 동일한 원소도 포함해 반환 (inclusive)  

- `subSet()` 메서드  
  - 값 A보다 크거나 같고, 값 B보다 작은 원소의 범위 접근
  - 첫번째 인자 : inclusive, 두번째 인자 : exclusive  

#### 3-2) `SortedSet` 적용하기  

```java
import java.util.SortedSet;
import java.util.TreeSet;

public class AccountMain {
    public static void main(String[] args) {
        TreeSet<Account> accountSet = new TreeSet<>();
        //... 

        Account range = new Account("", 10, ""); //범위 지정 (나이 10살 기준)

        SortedSet<Account> underTenSet = accountSet.headSet(range); //10살 미만
        SortedSet<Account> aboveTenSet = accountSet.tailSet(range); //10살 이상

        System.out.println("10살 미만 회원 출력");
        for (Account member : underTenSet) {
            System.out.println(member);
        }

        System.out.println("10살 이상 회원 출력");
        for (Account member : aboveTenSet) {
            System.out.println(member);
        }
    }
}
``` 

```
//출력결과
10살 미만 회원 출력
Account{name='맹구', age=5, id='boo'}
Account{name='짱구', age=5, id='ShinNohara'}
10살 이상 회원 출력
Account{name='원숭이', age=10, id='monkey'}
Account{name='홍길동', age=12, id='honggildong'}
```






