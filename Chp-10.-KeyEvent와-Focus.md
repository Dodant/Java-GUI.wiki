### Focus : 입력가능한 컴포넌트가 여러개 있을 때 입력받을 수 있는 독점 권한

`***.setFocusable(Boolean)`

```java
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;
import java.util.*;

public class KeyFocusPlay extends JFrame {

	int num;
	JPanel[] panel = new JPanel[3];
	JLabel[] label = new JLabel[3];
	MyListener Listener = new MyListener();

	KeyFocusPlay() {
		setTitle("Focus 예제");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		this.setLayout(new GridLayout());
		for (int i = 0; i < 3; i++) {
			panel[i] = new JPanel();
			label[i] = new JLabel("label " + (i + 1));
			panel[i].addKeyListener(Listener);
			panel[i].addFocusListener(Listener);
			panel[i].add(label[i]);
			panel[i].setFocusable(true);
			this.add(panel[i]);
		}
		panel[0].setBackground(Color.BLUE);
		panel[1].setBackground(Color.WHITE);
		panel[2].setBackground(Color.RED);
		setSize(500, 200);
		this.setVisible(true);
		panel[0].requestFocus();
	}

	class MyListener extends KeyAdapter implements FocusListener {
		public void keyPressed(KeyEvent e) {
			JPanel tp = (JPanel) e.getSource();
			if (tp == panel[0])
				num = 0;
			else if (tp == panel[1])
				num = 1;
			else
				num = 2;

			label[num].setText(KeyEvent.getKeyText(e.getKeyCode()));
			System.out.println("현재 패널은 " + (num) + "번 입니다.");
			if (e.getKeyChar() == 'q') {
				panel[0].requestFocus();
			} else if (e.getKeyChar() == 'w') {
				panel[1].requestFocus();
			} else if (e.getKeyChar() == 'e') {
				panel[2].requestFocus();
			}
		}
		public void focusGained(FocusEvent e) {
			JPanel tp = (JPanel) e.getSource();
			if (tp == panel[0])
				num = 0;
			else if (tp == panel[1])
				num = 1;
			else
				num = 2;
			System.out.println(num + " focus gain");
		}
		public void focusLost(FocusEvent e) {
			JPanel tp = (JPanel) e.getSource();
			if (tp == panel[0])
				num = 0;
			else if (tp == panel[1])
				num = 1;
			else
				num = 2;
			System.out.println(num + " focus lost");
		}
	}
	public static void main(String[] args) {
		new KeyFocusPlay();
	}
}
```

## Focus를 받으면 대문자로 바뀌는 프로그램
```java
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;
import java.util.*;

public class WhatIsFocus extends JFrame implements FocusListener{
	public WhatIsFocus() {
		setTitle("What Is Focus?");
		setLayout(new FlowLayout());
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		
		JButton btn1 = new JButton("A");
		JButton btn2 = new JButton("B");
		JButton btn3 = new JButton("C");
		btn1.addFocusListener(this);
		btn2.addFocusListener(this);
		btn3.addFocusListener(this);
		add(btn1); add(btn2); add(btn3);
		
		setSize(300, 100);
		setVisible(true);
	}
	@Override
	public void focusGained(FocusEvent e) {
		JButton btnA = (JButton) e.getSource();
		btnA.setText(btnA.getText().toUpperCase());
	}
	@Override
	public void focusLost(FocusEvent e) {
		JButton btnA = (JButton) e.getSource();
		btnA.setText(btnA.getText().toLowerCase());
	}
        public static void main(String[] args){
		new WhatIsFocus();
	}
}
```

```java
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;
import java.util.*;

public class WhatIsFocus extends JFrame implements FocusListener{
	
	int count = 0;
	
	public WhatIsFocus() {
		setTitle("What Is Focus?");
		setLayout(new FlowLayout());
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		
		JButton btn1 = new JButton("A");
		JButton btn2 = new JButton("B");
		JButton btn3 = new JButton("C");
		btn1.addFocusListener(this);
		btn2.addFocusListener(this);
		btn3.addFocusListener(this);
		add(btn1); add(btn2); add(btn3);
		
		setSize(300, 100);
		setVisible(true);
	}
	@Override
	public void focusGained(FocusEvent e) {
		JButton btnA = (JButton) e.getSource();
		btnA.setText(btnA.getText().toUpperCase());
		System.out.println(btnA.getText());
		System.out.println(count + " gained");
		count++;
	}
	@Override
	public void focusLost(FocusEvent e) {
		JButton btnA = (JButton) e.getSource();
		btnA.setText(btnA.getText().toLowerCase());
	}
	public static void main(String[] args){
		new WhatIsFocus();
	}
}
```