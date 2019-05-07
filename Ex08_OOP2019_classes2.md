### Person.java
``` java
public class Person {
	String name;
	String sex;
	int age;
	
	public Person() {
		name = "똑바로 해라";
		sex = "안 가르쳐 주지";		
	}
	public Person(String name, String sex) {
		this.name = name;
		this.sex = sex;
		age = 0;			
	}
	
	public void showInfo() {
		System.out.println("Person Info --");
		System.out.println(name + ": 성별:" + sex + ": 나이:"+age);
	}

}
```

### Student.java
``` java
public class Student extends Person {
	
	String school;
	int grade;
	
	public Student(String name, String sex) {
		super(name, sex);
	}
	
	public void setStudentInfo(String school, int grade) {
		this.school = school;
		this.grade = grade;
	}
}
```

### ClassCasting.java
``` java
public class ClassCasting {
	
	public static void main(String[] argv) {
		Person myPerson = new Person("강영민", "남");
		myPerson.age = 18;		
		myPerson.showInfo();
		
		Student myStudent = new Student("홍길동", "여");
		myStudent.age = 17;
		myStudent.setStudentInfo("동명대학교", 2);		
		myStudent.showInfo();
				
	}

}
```