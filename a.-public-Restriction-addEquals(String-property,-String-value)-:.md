a.	public Restriction addEquals(String property, String value) :
Method is used to add “WHERE” condition with “=” given property and String value. If already any Restriction added before then it automatically add ‘AND’ Operator inside query. 
Example:
restriction.addEquals (“Column”,”value”);
restriction.addEquals (“Rollno”,”1”);
i.e   “WHERE  Rollno=’1’
restriction.addEquals (“Dept”,”IT”);
i.e   “WHERE  Rollno=’1’ AND Dept=’IT’
