
```java
import java.awt.*;  
import javax.swing.*;

public class Layout extends JFrame {  
	public Layout(){  
		Container cp = getContentPane();  
		setLayout(null);  
  
		for(int i = 0; i < 26; i++){  
			JButton btA = new JButton(Character.toString((char)('A'+ i)));  
			btA.setBounds(i*15, 600-i*20, 50, 30);  
			add(btA);  
		}  
  
		// JButton btA = new JButton("A");  
		// btA.setBounds(0, 0, 100, 30);  
		// JButton btB = new JButton("AA");  
		// btB.setBounds(100, 100, 100, 30);  
		// JButton btC = new JButton("AAAA");  
		// btC.setBounds(200, 200, 100, 30);  
		// add(btA);  
		// add(btB);  
		// add(btC);  
		  
		// setLayout(new BoxLayout(cp, BoxLayout.Y_AXIS));  
		// Box box1 = Box.createHorizontalBox();  
		// JButton btnA = new JButton("Never see me coming");  
		// JButton btnB = new JButton("I'll turn you down");  
		// JButton btnC = new JButton("When you need me the most");  
		// box1.add(btnA);  
		// box1.add(Box.createHorizontalGlue());  
		// box1.add(btnB);  
		// box1.add(Box.createHorizontalGlue());  
		// box1.add(btnC);  
		  
		  
		// Box box2 = Box.createHorizontalBox();  
		// JButton btnA2 = new JButton("Never");  
		// JButton btnB2 = new JButton("turn");  
		// JButton btnC2 = new JButton("the most");  
		// box2.add(Box.createHorizontalGlue());  
		// box2.add(btnA2);  
		// box2.add(Box.createHorizontalGlue());  
		// box2.add(btnB2);  
		// box2.add(Box.createHorizontalGlue());  
		// box2.add(btnC2);  
		// box2.add(Box.createHorizontalGlue());  
		//  
		// add(box1);  
		// add(box2);  
	  
		setTitle("Hello");  
		setDefaultCloseOperation(EXIT_ON_CLOSE);  
		setVisible(true);  
		setSize(600,600);  
	}  
	public static void main(String[] args) {  
		new Layout();  
	}  
}
```

`createHorizontalGlue()`나 `createHorizontalStrut(100)`은 **Static**이라 클래스명.~~~로 실행해야한다.