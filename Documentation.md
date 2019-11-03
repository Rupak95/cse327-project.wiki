A DocBlock is a piece of inline documentation in our source code that informs that what a class, method or other Structural Element its function is.
Definition and recognizes the following Structural Element:
•	Function
•	Constant
•	Class
•	Interface
•	Trait
•	Class constant
•	Property
•	Method                                                    
DocBlocks are always enclosed in a comment-type, called DocComment, that starts with /** and ends with */. Each line in between the opening and closing statement should start with an asterisk (*). Every DocBlock precedes exactly one Structural Element and all contents of the DocBlock apply to that associated element.

For a example:


           <?php
      /**
      * This is a DocBlock.
      */
      function associatedFunction()
     {
     }
File-level DocBlocks:
<?php
/**
 * I belong to a file
 */

/**
 * I belong to a class
 */
class Def
{
}
However in the following example the DocBlock belongs to the class:


<?php
/**
 * I belong to a class
 */

class Def
{
}

EXAMPLE of DOCBLOCK:


<?php
 /**
  * A summary informing the user what the associated element does.
  *
  * A *description*, that can span multiple lines, to go _in-depth_ into the details of this element
  * and to provide some background information or textual references.
  *
  * @param string $myArgument With a *description* of this argument, these may also
  *    span multiple lines.
  *
  * @return void
  */
  function myFunction($myArgument)
  {
  }


   Line 2:
shows that a DocBlock starts with the opening sequence /**.

   Line 3:
has an example of a Summary. This is, usually, a single line but may cover multiple lines as long as the end of the summary, as defined in the previous chapter, is not reached.
Line 5 and 6:
show an example of a Description, which may span multiple lines and can be formatted using the Markdown markup language. Using Markdown you can make text bold, italic, add numbered lists and even provide code examples.
     Line 8 and 11:
show that you can include tags with your DocBlocks to provide additional information about the succeeding element. In this example we declare that the argument $myArgument is of type string, with a description what this argument represents, and we declare that the return value for this method is void, which means that there is no value returned.
      Line 12:
shows the closing statement */, which is the same as that for a multiline comment (/* .. */).



           <?php
      /**
      * This is a DocBlock.
      */
      function associatedFunction()
     {
     }
File-level DocBlocks:
<?php
/**
 * I belong to a file
 */

/**
 * I belong to a class
 */
class Def
{
}
However in the following example the DocBlock belongs to the class:


<?php
/**
 * I belong to a class
 */

class Def
{
}

EXAMPLE of DOCBLOCK:


<?php
 /**
  * A summary informing the user what the associated element does.
  *
  * A *description*, that can span multiple lines, to go _in-depth_ into the details of this element
  * and to provide some background information or textual references.
  *
  * @param string $myArgument With a *description* of this argument, these may also
  *    span multiple lines.
  *
  * @return void
  */
  function myFunction($myArgument)
  {
  }


   Line 2:
shows that a DocBlock starts with the opening sequence /**.

   Line 3:
has an example of a Summary. This is, usually, a single line but may cover multiple lines as long as the end of the summary, as defined in the previous chapter, is not reached.
Line 5 and 6:
show an example of a Description, which may span multiple lines and can be formatted using the Markdown markup language. Using Markdown you can make text bold, italic, add numbered lists and even provide code examples.
     Line 8 and 11:
show that you can include tags with your DocBlocks to provide additional information about the succeeding element. In this example we declare that the argument $myArgument is of type string, with a description what this argument represents, and we declare that the return value for this method is void, which means that there is no value returned.
      Line 12:
shows the closing statement */, which is the same as that for a multiline comment (/* .. */).


 















