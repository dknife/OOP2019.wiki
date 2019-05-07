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