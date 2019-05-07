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
	
	public void showInfo() {
		System.out.println("Student Info --");
		System.out.println(name + ": 성별:" + sex + ": 나이:"+age);
		System.out.println("학교:" + school + ": 학년:"+grade);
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
				
		// upcasting example
		Student aStudent = new Student("임꺽정", "남");
		aStudent.setStudentInfo("부경대학교", 2);
		Person person = aStudent;
		person.age = 20;
		person.showInfo();
		
		// downcasting example
		Student s1 = (Student) person;
		s1.setStudentInfo("동명대학교", 1);
		s1.showInfo();
		
		Student s2 = (Student) myPerson;
		s2.setStudentInfo("부경대학교", 2);
		s2.showInfo();
		
		
	}

}
```