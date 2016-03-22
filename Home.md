Takes in first name and last name of actors in the cmd line arguments and returns the movies both actors have starred in.
Allowed to take more than just 2 actors.
ex. java bothStarredIn Brad Pitt George Clooney Matt Damon
return: 
12 rows returned from query:

101 Sexiest Celebrity Bodies ; 2005
Confessions of a Dangerous Mind ; 2002
Hope for Haiti Now: A Global Benefit for Earthquake Relief ; 2010
Ocean's Thirteen ; 2007
Ocean's Twelve ; 2004
Ocean's Eleven ; 2001
Shirtless: Hollywood's Sexiest Men ; 2002
Oscar, que empiece el espectáculo ; 2008
Tsunami Aid: A Concert of Hope ; 2005
Bruce Willis ; 2005
The Making of 'Ocean's Twelve' ; 2004
The Making of 'Ocean's Eleven' ; 2001

Please download the IMDB dump from http://www.imdb.com/interfaces to use from local db server.


import java.sql.*;

public class bothStarredIn{
	
	public static void main(String[] args) throws Exception {
			
		String url = "jdbc:mysql://localhost:3306/";
		String user = "root";
		String dbName = "imdb";
		String password = "replace_own_password_for_root_here";
		String sslVer = "?useSSL=false";
		
		String where = "";//starting from the where part of the query
		String selectFrom = "select m.name, m.year from movie as m ";
		String exists = "";
		String[] holder = new String[args.length/2+1];
		
		if(args.length%2 != 0 ){//checks for odd numbered arguments
			System.out.println("No odd numbered arguments allowed! Please enter both first and last name of each actor and try again.");
			System.exit(0);
		}
		
		//string builder for the main objective: find mutual movies of listed actors
		for(int i = 0; i < args.length && args.length % 2 == 0; i+=2){//args[0] is the first celeb and increments by 2 to capture first and last name of actors
			if(i == 0) where += "where m.id in(select c.mid from casts as c, actor as a where a.fname = '" + args[i] +  "' and a.lname = '" + args[i+1] + "' and a.id=c.aid)";
			else where += " and m.id in(select c.mid from casts as c, actor as a where a.fname = '" + args[i] + "' and a.lname = '" + args[i+1] + "' and a.id=c.aid)"; 
		}
		//string builder query to check if the actors exist in the database
		for(int i = 0, j = 0; i < args.length && args.length % 2 == 0; i+=2, j++){//check each individual pair of args if they exist
			exists = "select fname, lname from actor where fname = '" + args[i] + "' and lname = '" + args[i+1] + "';";
			holder[j] = exists;//each index of holder holds the query statement checking the validity of each actor
		}	
		
		//loading the JDBC driver using java
		try{
			Class.forName("com.mysql.jdbc.Driver");
			System.out.println("JDBC successfully loaded the driver.");
		}
		
		catch(Exception e){
			System.out.println("Failed to load JDBC driver");
		}
		
		Connection conn = null;//references to the data structure that stores information on the network connection
		Statement stmt = null;//used to execute a SQL statement by sending to database
		
		//connecting to the database
		try{
			conn = DriverManager.getConnection(url + dbName + sslVer, user, password);
			stmt = conn.createStatement();
			System.out.println("Successfully connected to the database.");
		}
		catch(Exception e){
			System.out.println("Problem connecting to " + url);
		}

		System.out.println();
		//try-catch to perform and call queries into the db

		for(int i = 0; i < args.length/2; i++){//checker to see if the actor name exists in the database
			String x = holder[i]; 
			if(x != null){
				ResultSet indb = stmt.executeQuery(x);
				//execute the query one name argument at a time
				if(indb.next() == false){
					System.out.println(args[i*2] + " " + args[i*2+1] + " does not exist in the imdb database. Please try a real actor.");
					if(i*2 == args.length-2)//when the last unknown actor has been found, exist after
					System.exit(0);
				}
			}
		}	
	
		//query statement for what we need
		ResultSet rset = stmt.executeQuery(selectFrom + where + ";");
		//ResultSet exist = stmt.executeQuery()

		if(args.length == 0){//catch and exit program if no arguments were made
			System.out.print("No arguments were made. Program will now exit.");
			System.exit(0);
		}
		


		if(rset.next() == false){//catch and exit program if the query returned nothing
			System.out.println("None of the actors starred in mutual movies. Please try again.");
			System.exit(0);
		}
		
		
		int numTuples = rset.last() ? rset.getRow() : 0;//Retrieves the last row number of the query

		System.out.println(numTuples + " rows returned from query:");
		System.out.println();
		
		rset.beforeFirst();//move cursor back to the beginning of the results
		
		while(rset.next()){
			for( int i = 1; i <= 2; i++){
				System.out.print(rset.getString(i));
				if(i!=2) System.out.print(" ; ");
			}
			numTuples++;//keeps track of # of rows in the query
			System.out.println();//indent to next tuple to print
			
		}

	     // Close the rsetSet
	     rset.close();

	     // Close the Statement
	     stmt.close();

	     // Close the connection
	     conn.close();   	
	}
}