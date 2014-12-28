Every Node in the AST are of type `ASTNode`, and they can be or a internal node of type `Node` or a leaf of type `Term`. A simply example how create an AST:
```
Term num = new Term (3);

Obj varA = new Obj();
varA.name = "a";
Term termA = new Term(varA); 

Node plus = new Node (Labels.Plus);
plus.addChildren (num1);
plus.addChildren (termA);
```

To cross the AST structure we can use the property `List<ASTNode> children{get;}`, that get the List<ASTNode> of the children. To check if a Node is a leaf can use the method `bool isTerminal()` and to get the value use the property `object value{get;}` or the method `string ToString()` to get the corresponding string. Below a simple method to print the AST:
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