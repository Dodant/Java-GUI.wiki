`label.setPreferredSize(new Dimension(50, 100));` 선호사이즈: 여건이 되면 이렇게 해줘라

```java
import javax.swing.border.*;
import javax.swing.*;
import java.awt.*;

public class BorderTest extends JFrame {
	int w = 280;
	int h = 40;
	int gap = 15;

	public BorderTest() {

		setBounds(100, 200, 630, 500);
		setLayout(null);
		setTitle("Border Example");

		JPanel p = new JPanel();
		p.setBounds(gap, gap, w, h);
		p.setBorder(new BevelBorder(BevelBorder.RAISED));// 타입 설정
		p.setLayout(new BorderLayout());
		p.add(new JLabel("BevelBorder(BevelBorder.RAISED)", JLabel.CENTER));
		add(p);

		JPanel p2 = new JPanel();
		p2.setBounds(gap * 2 + w, gap, w, h);
		p2.setBorder(new BevelBorder(BevelBorder.LOWERED));
		p2.setLayout(new BorderLayout());
		p2.add(new JLabel("BevelBorder(BevelBorder.LOWERED)", JLabel.CENTER));
		add(p2);

		JPanel p3 = new JPanel();
		p3.setBounds(gap, gap * 2 + h, w, h);
		p3.setBorder(new LineBorder(Color.red, 5));// 색과 두께 설정
		p3.setLayout(new BorderLayout());
		p3.add(new JLabel("LineBorder(Color.red,5)", JLabel.CENTER));
		add(p3);

		JPanel p4 = new JPanel();
		p4.setBounds(gap * 2 + w, gap * 2 + h, w, h);
		p4.setBorder(new EmptyBorder(5, 5, 5, 5));
		p4.setLayout(new BorderLayout());
		p4.add(new JLabel("EmptyBorder(5,5,5,5)", JLabel.CENTER)); // 테두리 공간을 5픽셀씩
		add(p4);

		JPanel p5 = new JPanel();
		p5.setBounds(gap, gap * 3 + h * 2, w, h);
		p5.setBorder(new EtchedBorder(EtchedBorder.RAISED)); // 타입 지정
		p5.setLayout(new BorderLayout());
		p5.add(new JLabel("EtchedBorder(EtchedBorder.RAISED)", JLabel.CENTER));
		add(p5);

		JPanel p6 = new JPanel();
		p6.setBounds(gap * 2 + w, gap * 3 + h * 2, w, h);
		p6.setBorder(new EtchedBorder(EtchedBorder.LOWERED));
		p6.setLayout(new BorderLayout());
		p6.add(new JLabel("EtchedBorder(EtchedBorder.LOWERED)", JLabel.CENTER));
		add(p6);

		JPanel p7 = new JPanel();
		p7.setBounds(gap, gap * 4 + h * 3, w, h);
		p7.setBorder(new SoftBevelBorder(SoftBevelBorder.RAISED)); // 타입 지정
		p7.setLayout(new BorderLayout());
		p7.add(new JLabel("SoftBevelBorder(SoftBevelBorder.RAISED)", JLabel.CENTER));
		add(p7);

		JPanel p8 = new JPanel();
		p8.setBounds(gap * 2 + w, gap * 4 + h * 3, w, h);
		p8.setBorder(new SoftBevelBorder(SoftBevelBorder.LOWERED));
		p8.setLayout(new BorderLayout());
		p8.add(new JLabel("SoftBevelBorder(SoftBevelBorder.LOWERED)", JLabel.CENTER));
		add(p8);

		JPanel p9 = new JPanel();
		p9.setBounds(gap, gap * 5 + h * 4, w * 2, h);
		p9.setBorder(new MatteBorder(new ImageIcon("line.png"))); // 타일 이미지 지정 (컬러 또는 타일이미지)
		p9.setLayout(new BorderLayout());
		p9.add(new JLabel("MatteBorder(new ImageIcon(\"line.png\"))", JLabel.CENTER));
		add(p9);

		JPanel p10 = new JPanel();
		p10.setBounds(gap, gap * 6 + h * 5, w * 2, h);
		p10.setBorder(new TitledBorder(new LineBorder(Color.blue, 5), "TITLE")); // 제목내용과 경계선 지정
		p10.setLayout(new BorderLayout());
		p10.add(new JLabel("TitledBorder(new LineBorder(Color.blue,5),\"TITLE\")", JLabel.CENTER));
		add(p10);

		JPanel p11 = new JPanel();
		p11.setBounds(gap, gap * 7 + h * 6, w * 2, h);
		p11.setBorder(new TitledBorder(new EmptyBorder(5, 5, 5, 5), "TITLE"));
		p11.setLayout(new BorderLayout());
		p11.add(new JLabel("TitledBorder(new EmptyBorder(5,5,5,5),\"TITLE\")", JLabel.CENTER));
		add(p11);

		JPanel p12 = new JPanel();
		p12.setBounds(gap, gap * 8 + h * 7, w * 2, h + 10);
		p12.setBorder(new TitledBorder(new MatteBorder(new ImageIcon("line.png")), "TITLE"));
		p12.setLayout(new BorderLayout());
		p12.add(new JLabel("TitledBorder(new MatteBorder(new ImageIcon(\"line.png\")),\"TITLE\")", JLabel.CENTER));
		add(p12);

		setVisible(true);
	}

	public static void main(String[] args) {
		new BorderTest();
	}
}
```


```java
import java.awt.*;
import javax.swing.*;
import javax.swing.border.Border;
import javax.swing.border.LineBorder;
import javax.swing.border.TitledBorder;

public class Test extends JFrame{
	Container cp = getContentPane();
	JPanel country = new JPanel();
	JPanel Tree = new JPanel();

	public Test(){
		setContentPane(cp);
		cp.setLayout(new FlowLayout());
		country.add(new JLabel("Korea"));
		country.add(new JLabel("Japan"));
		country.add(new JLabel("China"));
		
		Border border = BorderFactory.createLineBorder(Color.RED);
		Border counBorder = BorderFactory.createTitledBorder(border, "나라");
		Border border1 = BorderFactory.createLineBorder(Color.RED);
		Border treeBorder = BorderFactory.createTitledBorder(border1, "꽃");
		
		Tree.add(new JLabel("소나무"));
		Tree.add(new JLabel("대나무"));
		Tree.add(new JLabel("벗꽃나무"));
		
		country.setBorder(counBorder);
		Tree.setBorder(treeBorder);
		
		cp.add(country);
		cp.add(Tree);
		
		setSize(300, 300);
		setLocationByPlatform(true);
		setVisible(true);
	}
	public static void main(String[] agrs){
		new Test();
	}
}
```