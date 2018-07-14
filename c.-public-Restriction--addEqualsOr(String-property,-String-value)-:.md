c.	public Restriction  addEqualsOr(String property, String value) :

This method is similar to addEquels() method but instead of ‘AND’ Operator it Add ‘OR’ Operator. This Method is used to add “WHERE” condition with “=” given property and String value. If already any Restriction added before then it automatically add ‘OR Operator inside query. 
Example:
restriction.addEquals (“Column”,”value”);
restriction.addEquals (“Rollno”,”1”);
i.e   “WHERE  Rollno=’1’
restriction.addEquals (“Dept”,”IT”);
i.e   “WHERE  Rollno=’1’ OR Dept=’IT’
