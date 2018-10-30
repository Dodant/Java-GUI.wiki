```java
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;

public class SwingAPIEx extends JFrame {
	Container contentPane;
	JButton b1;

	SwingAPIEx() {
		setTitle("Swing 공통 메소드 예제");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		contentPane = getContentPane();
		contentPane.setLayout(new FlowLayout());

		// "위치와 크기 정보" 버튼 생성
		b1 = new JButton("위치와 크기 정보");
		b1.addActionListener(new MyButtonListener());
		contentPane.add(b1);

		setSize(250, 200);
		setVisible(true);
	}
	class MyButtonListener implements ActionListener {
		@Override
		public void actionPerformed(ActionEvent e) {

			// 선택된 버튼 알아내기
			JButton b1 = (JButton) e.getSource();

			System.out.println("버튼의 위치와 크기");
			System.out.println("위치 =(" + b1.getX() + "," + b1.getY() + ")");
			System.out.println("크기 =(" + b1.getWidth() + "," + b1.getHeight() + ")");
			Point p = b1.getLocationOnScreen();
			System.out.println("스크린 좌표상에서의 컴포넌트 좌표 =(" + p.x + ", " + p.y + ")");

			// 부모 컨테이너의 주소를 알아 낸다.
			JPanel c = (JPanel) b1.getParent();
			System.out.println("컨텐트팬의 위치와 크기");
			System.out.println("위치 =(" + c.getX() + "," + c.getY() + ")");
			System.out.println("크기 =(" + c.getWidth() + "," + c.getHeight() + ")");
		}
	}
	public static void main(String[] args) {
		new SwingAPIEx();
	}
}
```


## 모양정보 가져오기
```java
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;

public class SwingAPIEx extends JFrame {
	Container contentPane;
	JButton b1, b2;

	SwingAPIEx() {
		setTitle("Swing 공통 메소드 예제");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		contentPane = getContentPane();
		contentPane.setLayout(new FlowLayout());

		// "위치와 크기 정보" 버튼 생성
		b1 = new JButton("위치와 크기 정보");
		b1.addActionListener(new MyButtonListener());
		contentPane.add(b1);

		// "모양 정보" 버튼 생성
		b2 = new JButton("모양 정보");
		b2.setOpaque(true); // 배경색이 변경이 가능하도록 설정
		b2.setForeground(Color.MAGENTA);
		b2.setBackground(Color.YELLOW);
		b2.setFont(new Font("고딕체", Font.ITALIC, 20));
		b2.addActionListener(new MyButtonListener());
		contentPane.add(b2);

		setSize(250, 200);
		setVisible(true);
	}
	class MyButtonListener implements ActionListener {
		@Override
		public void actionPerformed(ActionEvent e) {
			// 선택된 버튼 알아내기
			Object source = e.getSource();

			// source 가 어떤 버튼인지 구분하고 이벤트 처리
			if (source == b1) {
				JButton b1 = (JButton) e.getSource();
				System.out.println("버튼의 위치와 크기");
				System.out.println("위치 =(" + b1.getX() + "," + b1.getY() + ")");
				System.out.println("크기 =(" + b1.getWidth() + "," + b1.getHeight() + ")");
				Point p = b1.getLocationOnScreen();
				System.out.println("스크린 좌표상에서의 컴포넌트 좌표 =(" + p.x + ", " + p.y + ")");

				// 부모 컨테이너의 주소를 알아 낸다.
				JPanel c = (JPanel) b1.getParent();
				System.out.println("컨텐트팬의 위치와 크기");
				System.out.println("위치 =(" + c.getX() + "," + c.getY() + ")");
				System.out.println("크기 =(" + c.getWidth() + "," + c.getHeight() + ")");

				// “모양 정보“ 버튼을 선택했을 경우
			} else if (source == b2) {
				System.out.println("폰트 =" + b2.getFont());
				System.out.println("배경색 =" + b2.getBackground());
				System.out.println("글자색 =" + b2.getForeground());
			}
		}
	}
	public static void main(String[] args) {
		new SwingAPIEx();
	}
}
```

### 작동하지 않는 버튼
```java
b3 = new JButton("작동하지 않는 버튼"); 
b3.setEnabled(false);`
```
`setEnabled(boolean)`으로 활성화/비활성화를 설정할 수 있다. 하지만 버튼이 사라지진 않는다.
버튼이 사라지게 하려면 `setVisible(false)`를 추가한다.


## setOpaque
```java
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;

public class SwingAPIEx extends JFrame {
	Container cp = getContentPane();;

	SwingAPIEx() {
		setTitle("Swing 공통 메소드 예제");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		setSize(300, 300);
		cp.setLayout(new FlowLayout());
		JPanel outer = new JPanel();
		outer.setBackground(Color.GREEN);
		outer.setLayout(new FlowLayout());
		JPanel inner = new JPanel();
		inner.setBackground(Color.YELLOW);
		inner.setLayout(new FlowLayout());
		
		JButton btn1 = new JButton("Button");
		btn1.setBackground(Color.WHITE);
		inner.add(btn1);
		outer.add(inner);
		cp.add(outer);
		
		inner.setOpaque(false);
		btn1.setOpaque(true);
		setVisible(true);
	}

	public static void main(String[] args) {
		new SwingAPIEx();
	}
}
```
### 외곽선 보이기
`inner.setBorder(BorderFactory.createLineBorder(Color.BLACK));`