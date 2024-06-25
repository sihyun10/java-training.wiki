### `Set`은 중복을 허용하지 않으며 순서를 보장하지 않는 자료구조이다.   

바로 이 `Set` 구조를 활용하여 간단하게 웹사이트에서 회원가입 기능을 구현해보고자 한다.   

그 전에 Set 인터페이스의 주요 구현체에 대해 짚고 넘어가자.   

|구현체|내용|용도|
|:---:|---|:---:|
|HashSet|입력한 순서를 보장하지 않는다.|데이터의 유일성만 중요하고, 순서가 중요하지 않은 경우|
|LinkedHashSet|입력한 순서를 정확히 보장한다.|삽입 순서를 유지해야 할 경우|
|TreeSet|데이터 값을 기준으로 정렬한다.|데이터들의정렬된 순서로유지하며 집합의 특성을 유지해야 할 경우|
----------------------------

**[문제]**  
웹사이트에서 회원가입을 하려할 때, 정보들을 입력받게 된다.  
입력받은 정보로 가입한적이 없는 회원이라면 가입 절차가 진행되지만,  
가입한적이 있는 회원이라면 가입 절차가 진행되지않고 `아이디찾기, 비번찾기`등의 방법을 권한다.  

위와같은 상황을 Java가 제공하는 컬렉션프레임워크의 `Set`을 사용해 구현해보자.

- 사용자가 회원가입을 하려한다.   
  - 이름 (`name`)
  - 나이 (`age`)
  - 아이디(`id`)
- 위 3가지 사항을 입력하면 회원가입이 된다.  
- 하지만, 위 3가지 사항이 같다면 중복 회원이 발생하기 때문에 가입하지 못한다.    

가입한 회원들을 저장해 출력해보자.    

<br>

**[문제 풀이]**   
저장되는 순서는 중요하지 않고, 중복 허용없이 고유한 회원들을 저장해준다.     
바로 java가 제공하는 `HashSet`을 사용하자.     

먼저 `Account` 클래스 정의를 해준다.  
```java
public class Account {
    private final String name;
    private final int age;
    private final String id;

    public Account(String name, int age, String id) {
        this.name = name;
        this.age = age;
        this.id = id;
    }

    @Override
    public String toString() {
        return "Account{" +
                "name='" + name + '\'' +
                ", age=" + age +
                ", id='" + id + '\'' +
                '}';
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Account account = (Account) o;
        return age == account.age && Objects.equals(name, account.name) && Objects.equals(id, account.id);
    }

    @Override
    public int hashCode() {
        return Objects.hash(name, age, id);
    }
}
```  

> 💡 `equals()`, `hashCode()`를 **@Override**(재정의) 해준 이유는?  
해시 인덱스가 충돌할 수도 있기에 `eqauls()`를 재정해준다.  
또한 `hashCode()`를 재정의하면 타입 관계없이 해시코드를 편리하게 구할 수 있다.  

> ⚡ 여기서 잠깐!!!    
`eqauls()`메서드를 사용하면 **논리적**으로 같은지 확인한다. (**동등성** 비교)  
그렇기에 `eqauls()`메서드를 재정의하지 않으면 물리적 비교를 하기 때문에   
논리적으론 같아도 객체의 참조값이 다르게 되면 다른 값이라 판단하게 된다.       


```java
public class AccountMain {
    public static void main(String[] args) {
        Set<Account> accountSet = new HashSet<>();
        accountSet.add(new Account("홍길동", 12, "honggildong"));
        accountSet.add(new Account("홍길동", 12, "honggildong"));
        accountSet.add(new Account("짱구", 5, "ShinNohara"));
        accountSet.add(new Account("맹구", 5, "boo"));

        for (Account account : accountSet) {
            System.out.println(account);
        }
    }
}
```  

#### 출력 결과  

```
Account{name='홍길동', age=12, id='honggildong'}
Account{name='맹구', age=5, id='boo'}
Account{name='짱구', age=5, id='ShinNohara'}
```

<br>

위의 결과를 보면 알 수 있듯이, `HashSet`은 입력한 순서를 보장하지 않아 출력이 어떻게 될지 모른다.  
하지만 Set 자료구조의 특징인 중복허용을 하지 않으면서 데이터를 저장하기 때문에, 순서가 중요하지 않는다면  
`HashSet`구현체를 사용하자.  

그 이유는 충분히 중복 회원을 저장하면 안되는 회원가입 기능을 잘 충족하고 있기 때문이다.  

------------------------------------------------------------------

#### 동일성(`Identity`) vs 동등성(`Equality`)  

- 동일성 : 두 객체의 참조가 동일한 객체를 가리키고 있는지 확인. == 연산자 사용.
- 동등성 : 논리적으로 두 객체가 같은지 확인. equals() 메서드 사용.  

```java
Account member1 = new Account("맹구", 5, "boo");
Account member2 = new Account("맹구", 5, "boo");

System.out.println(member1 == member2); //false
System.out.println(member1.equals(member2)); //true
```

`member1`과 `member2`는 다른 참조값을 가지고 있기 때문에 물리적으로는 다른 값이 맞다.  
하지만 완전히 똑같은 Account 계정이다. 따라서 논리적으로 두개의 값이 같으면 참조값이 달라도 같다고 할 수 있다.  

그러므로 `HashSet`을 사용할때, equals() 메서드를 재정의하여, 논리적으로 같으면 같은 값으로 보고, 중복을 제거해주면 된다.  
재정의를 하지 않으면, ==연산자를 사용하는 동일성을 적용시키기 때문이다.  
같은 회원이더라도 같다고 보지 않고, 중복 값을 저장해주게 되는 것이다.