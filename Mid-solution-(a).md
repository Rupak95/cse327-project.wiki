![sol a](https://github.com/Rupak95/cse327-project/blob/master/Capture.PNG)


<?php

class MATHBOOK {
    
       public $name;
    
       public $color;
      
    /**

    *(this is DOCBLOCL documentation) constructor

        */
    
    function __construct($name) {
      
    $this->name = $name;
      
  }
    
  function get_name()

  {

    return $this->name;

  }
    
}

$CALCULAS = new MATHBOOK("CALCULAS");

echo $CALCULAS->get_name();

?>
