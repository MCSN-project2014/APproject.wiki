Every Node in the abstract syntax tree (AST) is of type `ASTNode` and can be either an internal node of type `Node` or a leaf of type `Term`. The following example shows how to create an AST:
```
Term num = new Term (3);

Obj varA = new Obj();
varA.name = "a";
Term termA = new Term(varA); 

Node plus = new Node (Labels.Plus);
plus.addChildren (num1);
plus.addChildren (termA);
```

To cross the AST structure the property `List<ASTNode> children{get;}` can be used, by getting the List<ASTNode> of the children. To check whether a Node is a leaf, one can use the method `bool isTerminal()`, analogously to get the value the property `object value{get;}` or the method `string ToString()` are available. Below a simple method which prints the AST is listed:
```
public static void printAST (ASTNode node){
    if (node != null){
	if (node.isTerminal())
            Console.WriteLine (node); /*the WriteLine method call the ToString() method of the node*/
	else{
	    Console.WriteLine (node); 
	    foreach (ASTNode n in node.children)
	        printAST (n);
	}
    }
}
```