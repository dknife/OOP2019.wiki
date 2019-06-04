``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class Test extends JFrame {
	
	int sum = 0;
	JLabel sumLabel = new JLabel("총 0원 입니다.");
	JRadioButton bob, guk, banchan;
	
	public Test() {
		setTitle("checkbox test");
		setSize(500,500);
		setLayout(new FlowLayout());
		
		ButtonGroup btnGroup = new ButtonGroup();
		
		bob = new JRadioButton("밥 (500원)");
		guk = new JRadioButton("국 (300원)");
		
		ImageIcon image = new ImageIcon("./images/banchan.jpg");
		ImageIcon sImage = new ImageIcon("./images/banchanChecked.jpg");
		banchan = new JRadioButton("600원", image);
		
		btnGroup.add(bob);
		btnGroup.add(guk);
		btnGroup.add(banchan);
		
		banchan.setSelectedIcon(sImage);
		MyItemListener itemListener = new MyItemListener();
		bob.addItemListener(itemListener);
		guk.addItemListener(itemListener);
		banchan.addItemListener(itemListener);
		
		add(bob);
		add(guk);
		add(banchan);
		add(sumLabel);
		
		setVisible(true);
	}
	
	public static void main(String[] argv) {
		new Test();
	}
	
	class MyItemListener implements ItemListener {
		public void itemStateChanged(ItemEvent e) {
			if(e.getStateChange() == ItemEvent.SELECTED ) {
				JRadioButton cb = (JRadioButton) e.getSource();
				if (cb== bob) sum += 500;
				else if (cb== guk) sum += 300;
				else sum += 600;				
			}
			else {
				JRadioButton cb = (JRadioButton) e.getSource();
				if (cb== bob) sum -= 500;
				else if (cb== guk) sum -= 300;
				else sum -= 600;	
			}
			sumLabel.setText("총액은 "+sum+"원입니다.");
		}	
	}
}

```