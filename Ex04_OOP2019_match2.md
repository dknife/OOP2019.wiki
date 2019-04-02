``` java
import java.util.Scanner;
public class Match {
	
	public static void main(String[] argv) {
		int strokes[][] = new int[2][3];
		Scanner myScanner = new Scanner(System.in);
		System.out.print("첫 번 째 사람의 이름 3자 각각의 획수:");
		for(int i=0;i<3;i++) {
			strokes[0][i] = myScanner.nextInt();
		}
		System.out.print("두 번 째 사람의 이름 3자 각각의 획수:");
		for(int i=0;i<3;i++) {
			strokes[1][i] = myScanner.nextInt();
		}
		System.out.print("두 사람의 이름 획수는: ");
		System.out.print(strokes[0][0]+","+strokes[0][1]+","+strokes[0][2] + ", 그리고 ");
		System.out.println(strokes[1][0]+","+strokes[1][1]+","+strokes[1][2]);
		
		int match[][] = new int[5][]; // 5 steps
		int nElements = 6;
		for(int i=0;i<match.length;i++) {
			match[i] = new int[nElements];
			nElements--;
		}
		for(int i=0;i<2;i++) { // 2인 
			for(int j=0; j<3; j++) { // 3글자
				match[0][j*2+i] = strokes[i][j];
			}
		}
		
		for(int e: match[0]) {
			System.out.print(e + " ");			
		}	System.out.println("계산을 시작합니다.");		
		
		for(int i=1; i<match.length; i++) {
			for(int j=0; j<match[i].length; j++) {
				match[i][j] = (match[i-1][j]+match[i-1][j+1])%10;
				System.out.print(match[i][j] + " ");
			}	System.out.println("");
		}
		int score = match[match.length-1][0]*10+match[match.length-1][1];
		System.out.println("두 사람은 "+score+"%로 잘 맞는 짝입니다.");
		System.out.println("이 결과는 당연히 엉터리이므로 기뻐하거나 슬퍼하지 마십시오.");
		
	}

}

```