```java

import javax.swing.*;
import java.awt.*;

public class LabelEx extends JFrame {
	Container contentPane;

	LabelEx() {
		setTitle("레이블 예제");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		contentPane = getContentPane();
		contentPane.setLayout(new FlowLayout());

		ImageIcon tigger = new ImageIcon("images/tigger.jpg");
		JLabel Label = new JLabel("사랑해요", tigger, SwingConstants.CENTER);
		contentPane.add(Label);

		setSize(400, 600);
		setVisible(true);
	}
	public static void main(String[] args) {
		new LabelEx();
	}
}
```