```java
import javax.swing.*;
import java.awt.*;

public class LayoutEx extends JFrame {
	LayoutEx() {
		makeUI();
		setTitle("Magnifique");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		setBackground(Color.BLACK);
		setSize(1000, 150);
		setVisible(true);
	}
	private void makeUI() {
		setLayout(new BoxLayout(getContentPane(), BoxLayout.Y_AXIS));

		Box box1 = Box.createHorizontalBox();
		for (char u = 'A'; u <= 'M'; u++) {
			box1.add(new JButton(Character.toString(u)));
			box1.add(Box.createHorizontalStrut(2));
			box1.add(Box.createVerticalGlue());
		}
		add(box1);
		
		Box box2 = Box.createHorizontalBox();
		for (char u = 'N'; u <= 'Z'; u++) {
			box2.add(new JButton(Character.toString(u)));
			box2.add(Box.createHorizontalStrut(2));
		}
		add(box2);
		
		Box box3 = Box.createHorizontalBox();
		for (int i = 0; i <= 12; i++) {
			box3.add(new JButton(Integer.toString(i)));
			box3.add(Box.createHorizontalStrut(2));
		}
		add(box3);
	}
	
	public static void main(String[] args) {
		new LayoutEx();
	}
}
```