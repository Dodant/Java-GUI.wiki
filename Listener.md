### 이벤트 리스너 작성 방법
1. 독립클래스로 작성
2. 내부클래스(inner class)로 작성
3. 익명클래스(anonymous class)로 작성


## 마우스를 클릭하면 클릭한 위치에 라벨이 재배치되는 프로그램
### Listener를 내부클래스로 작성
**인터페이스를 구현할 때 재작성하지 않더라도 모든 추상 메소드를 가져와야 한다**
```java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;

public class BoxLay extends JFrame {
	private JLabel la = new JLabel("Hello"); // "Hello" 문자열을 출력하기 위한 레이블 컴포넌트

	public BoxLay() {
		setTitle("Mouse 이벤트 예제");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		Container c = getContentPane();
		c.addMouseListener(new MyMouseListener());	// 컨텐트팬에 이벤트 리스너 달기
		c.setLayout(null); 				// 컨텐트팬의 배치관리자 삭제
		la.setSize(50, 20);				// 레이블의 크기 50x20 설정
		la.setLocation(30, 30); 			// 레이블의 위치 (30,30)으로 설정
		c.add(la); 					// 레이블 컴포넌트 삽입
		setSize(300, 300);
		setVisible(true);
	}
	// Mouse 리스너 구현
	class MyMouseListener implements MouseListener {
		public void mousePressed(MouseEvent e) {
			int x = e.getX(); 	// 마우스 클릭 좌표 x
			int y = e.getY(); 	// 마우스 클릭 좌표 y
			la.setLocation(x, y); 	// 레이블의 위치를 (x,y)로 이동
		}
                public void mouseEntered(MouseEvent e) {
	        }
                public void mouseExited(MouseEvent e) {
	        }
	        public void mouseReleased(MouseEvent e) {
	        }
	        public void mouseClicked(MouseEvent e) {
	        }
        }
	public static void main(String[] args) {
		new BoxLay();
	}
}
```



## 버튼 위에 마우스를 올리면 버튼을 색깔이 바뀌는 프로그램
### Listener를 독립으로 외부에 작성
```java
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;

public class BoxLay extends JFrame {
	BoxLay() {
		setTitle("버튼에 Mouse 이벤트 리스너 작성");
		setLayout(new FlowLayout());
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

		JButton btn = new JButton("Mouse Event 테스트 버튼");
		btn.setBackground(Color.YELLOW);
		MyMouseListener listener = new MyMouseListener();
		btn.addMouseListener(listener);
		add(btn);
		setSize(300, 150);
		setVisible(true);
	}
	public static void main(String[] args) {
		new BoxLay();
	}
}
class MyMouseListener implements MouseListener {
	public void mouseEntered(MouseEvent e) {
		JButton btn = (JButton) e.getSource();
		btn.setBackground(Color.RED);
	}
	public void mouseExited(MouseEvent e) {
		JButton btn = (JButton) e.getSource();
		btn.setBackground(Color.YELLOW);
	}
        public void mousePressed(MouseEvent e) {
	}
	public void mouseReleased(MouseEvent e) {
	}
	public void mouseClicked(MouseEvent e) {
	}
}

```



## 버튼을 누르면 또 다른 버튼의 색깔을 바꾸는 프로그램
### 익명클래스로 작성. BUT 아래처럼 세 버튼마다 익명클래스를 작성할 경우에는 부적합
**간단한 Listener의 경우 익명클래스를 사용**
```java
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;

public class BoxLay extends JFrame {
	BoxLay() {
		setTitle("버튼에 Mouse 이벤트 리스너 작성");
		setLayout(new FlowLayout());
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

		JButton btnA = new JButton("Red");  
		JButton btnB = new JButton("Blue");  
		JButton btnC = new JButton("Yellow");
		JButton btn4 = new JButton("");
		btnA.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				btn4.setBackground(Color.RED);
			}
		});
		btnB.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				btn4.setBackground(Color.BLUE);
			}
		});
		btnC.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				btn4.setBackground(Color.YELLOW);
			}
		});
		add(btnA);
		add(btnB);
		add(btnC);
		add(btn4);
		setSize(300, 150);
		setVisible(true);
	}
	public static void main(String[] args) {
		new BoxLay();
	}
}

```

**ActionEvent e는 이벤트객체**


## 마우스를 버튼 위로 올리면(mouseEntered) 소문자로 바뀌는 프로그램
```java
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;

public class BoxLay extends JFrame {
	BoxLay() {
		setTitle("버튼에 Mouse 이벤트 리스너 작성");
		setLayout(new FlowLayout());
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

		JButton btnA = new JButton("A");
		for (int i = 0; i < 26; i++) {
			btnA = new JButton(Character.toString((char)('A'+ i)));
			btnA.addMouseListener(new MouseListener() {
				public void mouseEntered(MouseEvent e) {
					JButton btnA = (JButton) e.getSource();
					btnA.setText(btnA.getText().toLowerCase());
				}
				public void mouseExited(MouseEvent e) {
					JButton btnA = (JButton) e.getSource();
					btnA.setText(btnA.getText().toUpperCase());
				}
				public void mouseClicked(MouseEvent arg0) {
				}
				public void mousePressed(MouseEvent e) {
				}
				public void mouseReleased(MouseEvent e) {
				}
			});
			btnA.setBounds(i*15, i*15, 50, 30);  
			add(btnA);
		}
		add(btnA);
		setSize(300, 150);
		setVisible(true);
	}
	public static void main(String[] args) {
		new BoxLay();
	}
}
```

```java
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;

public class BoxLay extends JFrame implements MouseListener {
	BoxLay() {
		setTitle("버튼에 Mouse 이벤트 리스너 작성");
		setLayout(new FlowLayout());
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

		JButton btnA = new JButton("");
		for (int i = 0; i < 26; i++) {
			btnA = new JButton(Character.toString((char)('A'+ i)));
			btnA.addMouseListener(this);
			btnA.setBounds(i*15, i*15, 50, 30);  
			add(btnA);
		}
		add(btnA);
		setSize(300, 150);
		setVisible(true);
	}
	public void mouseEntered(MouseEvent e) {
		JButton btnA = (JButton) e.getSource();
		btnA.setText(btnA.getText().toLowerCase());
	}
	public void mouseExited(MouseEvent e) {
		JButton btnA = (JButton) e.getSource();
		btnA.setText(btnA.getText().toUpperCase());
	}
	public void mouseClicked(MouseEvent arg0) {
	}
	public void mousePressed(MouseEvent e) {
	}
	public void mouseReleased(MouseEvent e) {
	}
	public static void main(String[] args) {
		new BoxLay();
	}
}
```

### Adapter 클래스로 작성
```java
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;

public class BoxLay extends JFrame{
	BoxLay() {
		setTitle("버튼에 Mouse 이벤트 리스너 작성");
		setLayout(new FlowLayout());
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

		JButton btnA = new JButton("");
		for (int i = 0; i < 26; i++) {
			btnA = new JButton(Character.toString((char)('A'+ i)));
			btnA.addMouseListener(new MyMouseAdapter());
			btnA.setBounds(i*15, i*15, 50, 30);  
			add(btnA);
		}
		add(btnA);
		setSize(300, 150);
		setVisible(true);
	}
	public static void main(String[] args) {
		new BoxLay();
	}
}

class MyMouseAdapter extends MouseAdapter{
	public void mouseEntered(MouseEvent e) {
		JButton btnA = (JButton) e.getSource();
		btnA.setText(btnA.getText().toLowerCase());
	}
	public void mouseExited(MouseEvent e) {
		JButton btnA = (JButton) e.getSource();
		btnA.setText(btnA.getText().toUpperCase());
	}
}
```

### Adapter 클래스를 익명클래스로 작성
```java
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;

public class BoxLay extends JFrame{
	BoxLay() {
		setTitle("버튼에 Mouse 이벤트 리스너 작성");
		setLayout(new FlowLayout());
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

		JButton btnA = new JButton("");
		for (int i = 0; i < 26; i++) {
			btnA = new JButton(Character.toString((char)('A'+ i)));
			btnA.addMouseListener(new MouseAdapter(){
				public void mouseEntered(MouseEvent e) {
					JButton btnA = (JButton) e.getSource();
					btnA.setText(btnA.getText().toLowerCase());
				}
				public void mouseExited(MouseEvent e) {
					JButton btnA = (JButton) e.getSource();
					btnA.setText(btnA.getText().toUpperCase());
				}
			});
			btnA.setBounds(i*15, i*15, 50, 30);  
			add(btnA);
		}
		add(btnA);
		setSize(300, 150);
		setVisible(true);
	}
	public static void main(String[] args) {
		new BoxLay();
	}
}
```