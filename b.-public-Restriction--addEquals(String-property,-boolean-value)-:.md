b.	public Restriction  addEquals(String property, boolean value) :
Method is used to add “WHERE” condition with “=” given property and Boolean value (true=1 and false=0). If already any Restriction added before then it automatically add ‘AND’ Operator inside query.
 Example:
 restriction.addEquals (“Column”,true/false)
restriction.addEquals (“status”,true);
i.e   “WHERE  status =1
