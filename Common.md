#### Available Methods
| Methods | Class | Description |
|--|--|--|
| generate(number, language) | SpellNumber | Spelling number into another language. Available language: id (default)|

##### Example

###### SpellNumber::generate()

Spelling number 225000

```
use Btx\Common\SpellNumber;
use Btx\Http\Response;

class UserController {

    /** function to spelling a number */
    ...
        $number = 225000;
        $spell = SpellNumber::generate($number);
        //$spell must be : "Dua Ratus Dua Puluh Lima Ribu"
        Response::ok('Uploaded',$spell)
    ...
}

```