<h2>5. Explanation of Queries</h2>

<h3>Operators</h3>

To use the infix and prefix queries, it's essential to understand the operators available. In this program, there are three types of <b>operators</b>, they are:

    AND operator - the set intersection of the results
    OR operator - the set union of the results
    NOT operator - the set difference, or the results other than that for the word in this NOT query

<h3>Infix and Prefix Queries</h3>

<b>Infix Queries</b> refer to the queries wherein the operators are declared between normal words. <b>Prefix Queries</b> refer to those queries wherein the operators are declared before normal words, the parentheses and comma are needed. <b>They can be nested as long as the fundamental rules of syntax are met.</b>

<b>In the follwing examples, operators are in uppercase for demonstartion, they are case-insensitive in the program.</b>

They are as follows:

    Infix Query:
    	Syntax: [Subquery] operator [Subquery]
    	e.g., "apple AND orange"


    Prefix Query:
    	Syntax: operator ([Subquery],[Subquery],[Subquery]...)
    	"AND(apple, orange)"

So, for the example above, the two queries are looking for set intersection of results of "apple" and "orange", or i.e., which webpage has both "apple" and "orange".

<h3>Rules for Infix Query</h3>

This section describes the fundamental rules for Infix Query. <b>The fundamental rule is that there must be an operator between any two subqueries or words. Further, both infix query and prefix query can be nested, thus there can be subquries.</b> For example:

    Query:
    "(whale and fish) and not elephant"

    Here, "whale and fish", "not elephant" are treated as subqueries.
    Between these two subquery, there (must) be an operator between them. In this example, the operator is AND operator.

<b>Parentheses can be used to indicate a subquery, which makes sure this subquery is processed in one go (being treated as a single result) rather then being seperated. By default, the whole query is always processed from left to right, so ordering does matter.</b>

<b>Queries with AND operators and OR operators are very similar. There must be two words or subqueries between AND operators and OR operators</b>, for example:

    "apple AND pig"
    "apple OR pig"

    However, the following queries are incorrect:
    "AND pig"
    "pig OR"

For queries with NOT operator, it's different. <b>NOT operator only accepts one subquery or one word on its right-hand side, subqueries must be covered with parentheses, else it may lead to unexpected results</b>. For example:

    This is a correct query:
    "NOT apple"

    This one is also correct, but more attention is needed:
    "NOT apple and orange"

    The parser will treat it as below, because no parentheses are provided:
    "NOT (apple and orange)"

    If you want to make sure the "NOT apple" is processed first, you will need to add parentheses as follows:
    "(NOT apple) and orange"

More examples of infix query:

    "whale and (apple or pig or dog)"
    "not dog and not pig"

<h3>Rules for Prefix Query</h3>

Prefix queries have more restriction on the syntax, however, it may be easier to use to build a query.<b> For each query or subquery, an operator must be declared at the beginnin, and there must be parentheses covering the rest of the subquery or words.</b> For example,

    "AND(apple, organge, food, OR(cat, dog), NOT(AND(apple, orange)), no, lol)"

    There can be unlimited number of words/subqueries within the parentheses within this AND query.

    "OR(apple, organge, food, OR(cat, dog), NOT(AND(apple, orange)), no, lol)"

    There can be unlimited number of words/subqueries within the parentheses within this OR query.

Based on the structure or syntax of prefix query, this becomes much clearer on how the query will be processed. <b>Generally, the subquery in the deeper level will be processed first. To be clear, this is processed recursively, so the results of subqueries must be got before we start processing the outter layer.</b>

<b>For AND and OR operators, there can be unlimited number of words/subqueries within the parentheses, however, for NOT operator, there can only be one word or one nested subquery in it.</b> For example,

    These are correct queries:
    "NOT(apple)"
    "NOT(AND(apple, orange))"
    "NOT(AND(apple, OR(orange, banana)))"

    This is an incorrect query:
    "NOT(apple, orange)"
