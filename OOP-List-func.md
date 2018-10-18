


```java
public int length() {
	// initialize something ...
	int len = 0;
	List list = this;
	while ( list instanceof Pair) {  // list.isPair() 
		Pair pair = (Pair)list;
		// do something
		len++;
		list = pair.second();
	}
	// finalize something...
	return len;
}
// print
public void print() {
	System.out.print("[");
	List list = this;
	Pair l = (Pair)list;

	while ( list.isPair() ) {
		System.out.print(l.first());
		System.out.print(l.second().isNull() ? "" : ",");
		list = l.second();
	}
	System.out.println("]");
}
//sum
public int sum() {
	int sum = 0;
	List list = this;
	Pair l = (Pair)list;
	while ( list.isPair() ) {
		sum = sum + l.first();
		list = l.second();
	}
	return sum;
}
//concat
public List concat(List l) {
	List list = this;

	if (this.isNull()) {return l;}
	else {
		Pair a = (Pair)list;
		return new Pair(a.first(),a.second().concat(l));
	}
}
//reverse
public List reverse() {
	List list = this;
	Pair l = (Pair)list;
	if ( list.isNull() ) return list;
	else return (list.reverse ()).concat (new Pair( l.first(), new NullList()));
}
//take
public List take(int n) {
	List list = new NullList();
	List l = this;

	if (l.isNull()) return l;
	else {		
	        while(n > 0) {
		        Pair a = (Pair)l;
			list = list.concat(new Pair(a.first(), new NullList()));
			l = a.second();
			n--;
		}
	        return list;
	}
}
//drop
public List drop(int n) {
	List list = this;
	if(this.isNull()) return this;
	else {
		Pair l = (Pair)this;
		while(n > 0) {
			list =  l.second();
			n--;
		}
		return list;
	}
}
```