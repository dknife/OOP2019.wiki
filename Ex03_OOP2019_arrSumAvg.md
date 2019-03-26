``` java
import java.util.Scanner;

public class ArrSumAvg {
	
	public static void main(String[] argv) {
		Scanner myScanner = new Scanner(System.in);
		
		float values[]; // 값을 저장할 배열
		System.out.print("몇 개의 수를 입력할 것인가요?");
		values = new float[myScanner.nextInt()];
		
		System.out.print(values.length+"개의 수를 입력하세요");
		for(int i=0; i<values.length; i++) {
			values[i] = myScanner.nextFloat();
		}
		float sum=0.0f;
		for(int i=0; i<values.length; i++) {
			sum += values[i];
		}
		System.out.print("수의 총합은 "+sum+"이며, 평균은 "+sum/values.length);	
	}

}

```