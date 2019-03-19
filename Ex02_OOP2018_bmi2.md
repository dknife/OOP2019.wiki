``` java
import java.util.Scanner;

public class BMICalc {

	public static void main(String[] argv) {
		float weight; // 체중
		float height; // 키
		
		Scanner myScanner = new Scanner(System.in);
		
		System.out.println("체중은? (kg)");
		weight = myScanner.nextFloat();
		System.out.println("키는? (m)");
		height = myScanner.nextFloat();
		
		float bmi = computeBMI(weight, height);
		
		System.out.println("Your BMI = " + bmi);
		
		System.out.println("당신은...");
		decision(bmi);
		
		myScanner.close();
		
	}
	
	static float computeBMI(float w, float h) {
		return w/(h*h);
	}
	
	static void decision(float bmi) {
		String result = null;
		if(bmi<18.5) {
			result = "저체중입니다.";
		}
		else if(bmi>=18.5 && bmi<25) {
			result = "정상체중입니다.";
		}
		else if(bmi>=25 && bmi<30) {
			result = "과체중입니다.";
		}
		else {
			result = "살 좀 빼시지...";
		}
		System.out.println(result);
	}
}

```