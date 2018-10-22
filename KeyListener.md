## 입력한 키의 getKeyCode와 getKeyChar를 알아내는 프로그램

`e.getKeyCode()` , `e.getKeyChar()` , `e.getKeyText()`

`contentPane.setFocusable(true);` , `contentPane.requestFocus();`의 위치가 중요
```java
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;

public class KeyListenerEx extends JFrame {
	JPanel contentPane = new JPanel();
	JLabel[] keyMessage;

	KeyListenerEx() {
		setTitle("KeyListener 예제");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		setContentPane(contentPane);
		contentPane.addKeyListener(new MyKeyListener());
		keyMessage = new JLabel[3];
		keyMessage[0] = new JLabel("  getKeyCode()  ");
		keyMessage[1] = new JLabel("  getKeyChar()  ");
		keyMessage[2] = new JLabel("  getKeyText()  ");
		for (int i = 0; i < keyMessage.length; i++) {
			contentPane.add(keyMessage[i]);
			keyMessage[i].setOpaque(true);  
                        // JComponent 컴포넌트에 바탕색을 지정하기 위해서는 사전에 컴포넌트가 불투명함을 지정하여야 한다.
			keyMessage[i].setBackground(Color.CYAN);
		}
		setSize(300, 150);
		setVisible(true);
		contentPane.setFocusable(true);
		contentPane.requestFocus();
	}

	class MyKeyListener extends KeyAdapter {
		public void keyPressed(KeyEvent e) {
			int keyCode = e.getKeyCode();
			char keyChar = e.getKeyChar();
			keyMessage[0].setText(Integer.toString(keyCode));
			keyMessage[1].setText(Character.toString(keyChar));
			keyMessage[2].setText(e.getKeyText(keyCode));
			System.out.println("KeyPressed");
		}
		public void keyReleased(KeyEvent e) {
			System.out.println("KeyReleased");
		}
		public void keyTyped(KeyEvent e) {
			System.out.println("KeyTyped");
		}
	}
	public static void main(String[] args) {
		new KeyListenerEx();
	}
}
```

## keyPressed()와 keyTyped()의 차이
### 문자키와 가상키
```JAVA
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;

public class MyKeyevent extends JFrame implements KeyListener {
	JPanel contentPane = new JPanel();
	JLabel lb = new JLabel();
	JLabel lb1 = new JLabel();

	MyKeyevent() {
		setTitle("KeyListener 예제");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		setContentPane(contentPane);
		setSize(300, 150);
		setVisible(true);
		lb.setText("Label");
		lb1.setText("Tag");
		contentPane.addKeyListener(this);
		contentPane.add(lb);
		contentPane.add(lb1);
		contentPane.setFocusable(true);
		contentPane.requestFocus();
	}
	public static void main(String[] args) {
		new MyKeyevent();
	}
	@Override
	public void keyPressed(KeyEvent e) {
		//non unicode일 때 많이 사용 (unicode 포함)
		int keyCode = e.getKeyCode();
		if(keyCode == KeyEvent.VK_SHIFT) 
			System.out.println("shift가 눌렸습니다");
		lb1.setText(e.getKeyText(keyCode));
	}
	@Override
	public void keyReleased(KeyEvent e) {
	}
	@Override
	public void keyTyped(KeyEvent e) {
		char keyChar = e.getKeyChar();
		if(keyChar == 'p') 
			System.out.println("p가 눌렸습니다");
		lb.setText(Character.toString(e.getKeyChar()));
	}
}
```

## HELLO 문자열을 움직이는 프로그램
```java
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;

public class FlyingTextEx extends JFrame {
	JPanel contentPane = new JPanel();
	JLabel la = new JLabel("HELLO");
	final int FLYING_UNIT = 10;

	FlyingTextEx() {
		setTitle("상,하,좌,우 키를 이용하여 텍스트 움직이기");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

		setContentPane(contentPane);
		contentPane.setLayout(null);
		contentPane.addKeyListener(new MyKeyListener());
		la.setLocation(50, 50);
		la.setSize(100, 20);
		contentPane.add(la);
		setSize(300, 300);
		setVisible(true);
		contentPane.setFocusable(true);
		contentPane.requestFocus();
	}

	class MyKeyListener extends KeyAdapter {
		public void keyPressed(KeyEvent e) {
			int keyCode = e.getKeyCode();
			switch (keyCode) {
			case KeyEvent.VK_UP:
				la.setLocation(la.getX(), la.getY() - FLYING_UNIT);
				break;
			case KeyEvent.VK_DOWN:
				la.setLocation(la.getX(), la.getY() + FLYING_UNIT);
				break;
			case KeyEvent.VK_LEFT:
				la.setLocation(la.getX() - FLYING_UNIT, la.getY());
				break;
			case KeyEvent.VK_RIGHT:
				la.setLocation(la.getX() + FLYING_UNIT, la.getY());
				break;
			}
		}
	}

	public static void main(String[] args) {
		new FlyingTextEx();
	}
}
```