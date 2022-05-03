# Unicode and String manipulations in UTF-8, UTF-16, ...

All about «Strings» for I/O - input and output - with the *real* world.

--- 

# Short Story

## Ada Language and Standard Libraries

```Ada
type String is array(Positive range <>) of Character;
type Wide_String is array(Positive range <>) of Wide_Character;
type Wide_Wide_String is array(Positive range <>) of Wide_Wide_Character;

package Ada.Strings.*_Bounded is
type Bounded_String is private;
type Bounded_Wide_String is private;
type Bounded_Wide_Wide_String is private;

package Ada.Strings.*_Unbounded is
type Unbounded_String is private;
type Unbounded_Wide_String is private;
type Unbounded_Wide_Wide_String is private;

package Ada.Strings.UTF_Encoding is
   type Encoding_Scheme is (UTF_8, UTF_16BE, UTF_16LE);
   subtype UTF_String is String;
   subtype UTF_8_String is String;
   subtype UTF_16_Wide_String is Wide_String;

package Ada.Strings.UTF_Encoding.*Strings
   function Convert
     (Item          : String / Wide_String / Wide_String;
      Input_Scheme  : Encoding_Scheme;
      Output_Scheme : Encoding_Scheme;
      Output_BOM    : Boolean  := False)
      return UTF_String / TF_8_String / UTF_16_Wide_String;
   function Encode 
     (Item          : String / Wide_String / Wide_String;
      Output_Scheme : Encoding_Scheme;
      Output_BOM    : Boolean  := False)
      return UTF_String / TF_8_String / UTF_16_Wide_String;
   function Decode 
     (Item          : UTF_String / TF_8_String / UTF_16_Wide_String)
      return String / Wide_String / Wide_String

```

## GNAT standard libraries extensions © Free Software Foundation, Inc./LGPL3

```Ada
package Ada.Wide_Wide_Characters.Unicode is
   function To_Lower_Case
     (U : Wide_Wide_Character) 
      return Wide_Wide_Character;
   function To_Upper_Case
     (U : Wide_Wide_Character)
      return Wide_Wide_Character;

package System.UTF_32 is
   type UTF_32 is range 0 .. 16#7FFF_FFFF#
   --  So far, the only defined character codes are in 0 .. 16#01_FFFF#
   function UTF_32_To_Upper_Case (U : UTF_32) return UTF_32;
   function UTF_32_To_Basic (U : UTF_32) return UTF_32;

package System.WCh_Cnv is
   type UTF_32_Code is range 0 .. 16#7FFF_FFFF#;
   type UTF_32_String is array (Positive range <>) of UTF_32_Code;
   function Char_Sequence_To_Wide_Char
     (C  : Character;
      EM : System.WCh_Con.WC_Encoding_Method) 
      return Wide_Character;
   function Char_Sequence_To_UTF_32
     (C  : Character;
      EM : System.WCh_Con.WC_Encoding_Method) 
      return UTF_32_Code;
   procedure Wide_Char_To_Char_Sequence
     (WC : Wide_Character;
      EM : System.WCh_Con.WC_Encoding_Method);
   procedure UTF_32_To_Char_Sequence
     (Val : UTF_32_Code;
      EM  : System.WCh_Con.WC_Encoding_Method);

package GNAT.Encode_UTF8_String is
  new GNAT.Encode_String (System.WCh_Con.WCEM_UTF8);
package GNAT.Decode_UTF8_String is
  new GNAT.Decode_String (System.WCh_Con.WCEM_UTF8);

package GNAT.Directory_Operations is
   subtype Dir_Name_Str is String;
```

## UXString  © Pascal Pignard /CeCILL V2.1

```Ada
package UXStrings is
   type Encoding_Scheme is (ASCII_7, Latin_1, UTF_8, UTF_16BE, UTF_16LE);
   subtype ASCII_Character is Ada.Characters.Handling.ISO_646;
   subtype ASCII_Character_Array is String with
        Dynamic_Predicate => (for all Item of ASCII_Character_Array => Item in ASCII_Character);
   subtype Latin_1_Character is Character;
   subtype Latin_1_Character_Array is String;
   subtype BMP_Character is Wide_Character;
   subtype BMP_Character_Array is Wide_String;
   subtype Unicode_Character is Wide_Wide_Character;
   subtype Unicode_Character_Array is Wide_Wide_String;

   subtype UTF_8_Character_Array is Ada.Strings.UTF_Encoding.UTF_String;
   subtype UTF_16_Character_Array is Ada.Strings.UTF_Encoding.UTF_String;

   type UXString is tagged private with
      Constant_Indexing => Element,
      Iterable          => (First => First, Next => Next, Has_Element => Has_Element, Element => Element),
      String_Literal    => From_Unicode;
   function To_UTF_8 
     (Source : UXString; 
      Output_BOM : Boolean := False) 
      return UTF_8_Character_Array;
   function From_UTF_8 (Source : UTF_8_Character_Array) return UXString;

   function To_UTF_16
     (Source : UXString; Output_Scheme : UTF_16_Encoding_Scheme; 
      Output_BOM : Boolean := False)
      return UTF_16_Character_Array;
   function From_UTF_16 
     (Source : UTF_16_Character_Array; 
      Input_Scheme : UTF_16_Encoding_Scheme)
      return UXString;

```

## DAK_simple_components © Dmitry A. Kazakov /LGPL2

> aicwl -- Ada Industrial Control Widgets Library<br>
> max_home_automation<br>
> GNOGA<br>
> Ada_GUI<br>



```Ada
package Strings_Edit.UTF8 is
   type Code_Point is mod 2**32;
   subtype UTF8_Code_Point is Code_Point range 0..16#10FFFF#;

   procedure Get
             (  Source  : String;
                Pointer : in out Integer;
                Value   : out UTF8_Code_Point
             );
   procedure Put
             (  Destination : in out String;
                Pointer     : in out Integer;
                Value       : UTF8_Code_Point
             );
   function Image (Value : UTF8_Code_Point) return String;

```

```Ada
package Strings_Edit.UTF8.Map is
   type Unicode_Set is (...) record
      Ptr : Code_Points_List_Ptr;
   end record;

   type Code_Points_List (Size : Positive) is (...) record
      Use_Count : Natural := 1;
      Length    : Natural := 0;
      Indicator : Unicode_Indicator_Function;
      Ranges    : Code_Points_Ranges (1..Size);
   end record;

   procedure Get
             (  Source  : String;
                Pointer : in out Integer;
                Blanks  : Unicode_Set
             );
   function Value
            (  Map     : Unicode_Mapping;
               Element : Character
            )  return UTF8_Code_Point;
   function Value
            (  Map     : Unicode_Mapping;
               Element : Wide_Character
            )  return UTF8_Code_Point;
   function Value
            (  Map     : Unicode_Mapping;
               Element : UTF8_Code_Point
            )  return UTF8_Code_Point;
   function To_Domain (Map : Unicode_Mapping) return String;
   function To_Mapping (From, To : String) return Unicode_Mapping;

```


## xmlada © ACT-Europe /LGPL2 

> gwindows/gnavi<br>
> VSS<br>


```Ada
package Unicode is
   type Unicode_Char is mod 2**32;

package Unicode.CES is
   subtype Byte_Sequence is String;
   type Byte_Order is (High_Byte_First, Low_Byte_First);
   type Bom_Type is
     (Utf8_All, Utf16_LE, Utf16_BE, Utf32_LE, Utf32_BE, Ucs4_BE, Ucs4_LE, Ucs4_2143, Ucs4_3412, Unknown);
   type Read_Function is access
     procedure (Str   : Byte_Sequence;
                Index : in out Positive;
                Char  : out Unicode_Char);
   type Encode_Function is access
   procedure (Char   : Unicode_Char;
              Output : in out Byte_Sequence;
              Index  : in out Natural);

package Unicode.CES.Utf32 is
   subtype Utf32_String is String;
   subtype Utf32_LE_String is Utf32_String;
   subtype Utf32_BE_String is Utf32_String;
   procedure Encode
     (Char   : Unicode_Char;
      Output : in out Byte_Sequence;
      Index  : in out Natural);
  procedure Read
     (Str   : Utf32_LE_String;
      Index : in out Positive;
      Char  : out Unicode_Char);

package Unicode.CES.Utf8 is
   subtype Utf8_String is String;
   procedure Encode
     (Char   : Unicode_Char;
      Output : in out Byte_Sequence;
      Index  : in out Natural);
   procedure Read
     (Str   : Utf8_String;
      Index : in out Positive;
      Char  : out Unicode_Char);
   function From_Utf32 (Str : Unicode.CES.Utf32.Utf32_LE_String)
      return Utf8_String;
   function To_Utf32 (Str : Utf8_String)
      return Unicode.CES.Utf32.Utf32_LE_String;
   function To_Unicode_LE
     (Str   : Utf8_String;
      Cs    : Unicode.CCS.Character_Set := Unicode.CCS.Unicode_Character_Set;
      Order : Byte_Order := Default_Byte_Order) return Utf8_String;
   function To_CS
     (Str   : Utf8_String;
      Cs    : Unicode.CCS.Character_Set := Unicode.CCS.Unicode_Character_Set;
      Order : Byte_Order := Default_Byte_Order) 
      return Utf8_String;
```

## MATRESHKA © Vadim Godunko /≈MIT

```Ada
package Matreshka.Internals.Unicode is
   type Code_Unit_16 is mod 2**16;
   type Code_Unit_32 is mod 2**32;
   subtype Code_Point is Code_Unit_32 range 0 .. 16#10_FFFF#;

package Matreshka.Internals.Unicode.Ucd is
   type Code_Point_Sequence is array (Sequence_Index range <>) of Code_Point;
   type Collation_Element is record
      Primary   : Collation_Weight;
      Secondary : Collation_Weight;
      Trinary   : Collation_Weight;
   end record;
   type Decomposition_Kinds is (Canonical, Compatibility);
   type Collation_Element_Sequence is
      array (Sequence_Index range <>) of Collation_Element;

package Matreshka.Internals.Utf16 is
   type Utf16_String_Index is mod 2 ** 32;
   type Utf16_String is array (Utf16_String_Index range <>) of aliased Utf16_Code_Unit;
   function Unchecked_To_Code_Point
    (Item     : Utf16_String;
     Position : Utf16_String_Index)
     return Matreshka.Internals.Unicode.Code_Point;
  
package Matreshka.Internals.Text_Codecs.UTF8 is
   type UTF8_State is mod 2 ** 8;
   type UTF8_Decoder is (...) record
      State : UTF8_State                               := 0;
      Code  : Matreshka.Internals.Unicode.Code_Unit_32 := 0;
   end record;

package Matreshka.Internals.Unicode.Properties is
   function Simple_Casefold_Mapping (Code : Code_Point) return Code_Point;
   function Simple_Lowercase_Mapping (Code : Code_Point) return Code_Point;
   function Simple_Titlecase_Mapping (Code : Code_Point) return Code_Point;
   function Simple_Uppercase_Mapping (Code : Code_Point) return Code_Point;

package Matreshka.Internals.Unicode.Normalization is
   procedure NFC / NFD / NFKC / NFKD
    (Source      : not null Matreshka.Internals.Strings.Shared_String_Access;
     Destination : in out Matreshka.Internals.Strings.Shared_String_Access);

package Matreshka.Internals.Strings is

```


---

# Analysis

## Definitions

«Strings» refer here as a user readable representation of text.

It is NOT the plain Ada type ’String’ encoded as array (<>) of Latin_1.Character

## Context

* Most (99%) of our plain text files are UTF-8 encoded
* Most (80%) of Web pages are encoded in UTF-8, the rest in Latin-1 .. Latin-15
* How are texts or Web pages in the Asian languages encoded ?
  * Dual direction (as in Sankrit)
* How are texts or Web pages in the Arabic languages encoded ?
  *  Right to left direction, Dual direction

There are a lot of (Open Source) libraries aiming to manipulate «Strings» with different representations and coding shemes.

The most notable ones are present in:

* GNAT standard libraries extensions
* AdaCore VSS
* MATRESHKA
* GNOGA
* UXString
* ...

## The needs

* Unicode Litterals in our Ada source files
* support of [Emoji](https://en.wikipedia.org/wiki/Emoji#Unicode_blocks)
* File I/O with UTF8 text files
* Console I/O with UTF8 (BSD, Linux),
* Windows Console I/O with Win-latin1 , ... 
* Filesystems names of files, directories
  * Apple HFS+, APFS  (UTF-8 FormD)
  * Microsoft NTFS
  * OpenZFS
  * Linux and BSD FS
  * 
  * Embedded systems ?
* Converting a file (ex: from latin-1/8bits to latin2/UTF-8)
>--The following steps are involved: (from Vadim Godunko)
>--     Latin1 string  (contains bytes associated with code points in Latin1)
>--       |    "use Unicode.CES.Basic_8bit.To_Utf32"
>--       v
>--     Utf32 latin1 string (contains code points in Latin1)
>--       |    "Convert argument to To_Utf32 should be
>--       v         Unicode.CCS.Iso_8859_1.Convert"
>--     Utf32 Unicode string (contains code points in Unicode)
>--       |    "use Unicode.CES.Utf8.From_Utf32"
>--       v
>--     Utf8 Unicode string (contains code points in Unicode)
>--       |    "Convert argument to From_Utf32 should be
>--       v         Unicode.CCS.Iso_8859_2.Convert"
>--     Utf8 Latin2 string (contains code points in Latin2)


## Questions

1. What is the *State of Art* ?
2. Which one is the best to Adopt ?
3. Do we need to design and implement a new definitive Universal «Strings» libary ?

## Benchmarking

### Apple Swift Standard Library

* [Swift](https://developer.apple.com/documentation/swift/string "Apple Developer Documentation")
 ** see [Topics](https://developer.apple.com/documentation/swift/string#topics) for the conversion functions

## Back to the basics

[UNICODE home page](https://home.unicode.org)
[Unicode® Technical Site](https://unicode.org/main.html)

### Vocabulary


* [Grapheme](https://en.wikipedia.org/wiki/Grapheme) : smallest functional unit of a writing system. A specific shape that represents any particular grapheme in a specific typeface is called a *glyph*
* [Glyph](https://en.wikipedia.org/wiki/Glyph) : graphical representation of a *Grapheme* (Cf. Type face)
* [Code Points](https://en.wikipedia.org/wiki/Code_point) : Code points usually represent a single grapheme; ranges from 0 to 0x10FFFF
* Unicode scalars: same as code points except the 2,048 surrogate code points in the range 0xD800 to 0xDFFF (used by the UTF-16 encoding to represent code points greater than 65,535)
* extended grapheme cluster: consists of one or more Unicode scalars.
 * Naming of characters
 * [Character Foldings](http://www.unicode.org/L2/L2000/00261-tr25-0d1.html) : Accent folding, Case folding, Final forms folding, Kana folding, Width folding
 * UCS Sequence Identifiers
 * Subsets
 * [UCS encoding forms](https://en.wikipedia.org/wiki/Comparison_of_Unicode_encodings): UTF-8 , UTF-16 , UTF-32 (UCS-4)
 * UCS Encoding schemes: UTF-8, UTF-16BE, UTF-16LE, UTF-16, UTF-32BE, UTF-32LE, UTF-32
 * Combining characters
 * Normalization forms: 'D', 'C', 'KD', 'KC' 
 *  'D' :: Decomposition in 2 or more Code Points
 *  'C' :: Composite characters (in 1 representation Code Points + possible marks)
 *  'K' :: K as Compatibility

Note (source [Wikipedia](https://en.wikipedia.org/wiki/Universal_Coded_Character_Set#Differences_from_Unicode) )
Some applications support ISO 10646 characters but do not fully support Unicode. One such application, Xterm, can properly display all ISO 10646 characters that have a one-to-one character-to-glyph mapping[clarification needed] and a single directionality. It can handle some combining marks by simple overstriking methods, but cannot display Hebrew (bidirectional), Devanagari (one character to many glyphs) or Arabic (both features).

ISO/IEC 10646:2017 = Unicode 10.0

 * Windows and Java are mostly UTF-16 systems
 * XML : UTF-8
 * HTTP headers : ASCII or [ISO-8859-1 Latin-1](https://en.wikipedia.org/wiki/ISO/IEC_8859-1)
 * Other systems: 8 bits ASCII or [ISO-8859-1 Latin-1](https://en.wikipedia.org/wiki/ISO/IEC_8859-1)

### Ada 2022 Language Reference

[RTFM](http://www.ada-auth.org/standards/2xrm/html/RM-TOC.html "Ada Reference Manual \(Ada 202x Draft 32\)")

#### RM§ 2.1 Character Set

The character repertoire for the text of an Ada program consists of the entire coding space described by the [ISO/IEC 10646:2017 Universal Coded Character Set](https://en.wikipedia.org/wiki/Universal_Coded_Character_Set). This coding space is organized in planes, each plane comprising 65536 characters.
(...)
** An Ada implementation shall accept Ada source code in UTF-8 encoding**, with or without a BOM

#### RM§ 2.3 Identifiers

An identifier shall only contain characters that may be present in Normalization Form KC (as defined by Clause 21 of ISO/IEC 10646:2017).
Two identifiers are considered the same if they consist of the same sequence of characters after applying locale-independent simple case folding, as defined by documents referenced in Clause 2 of ISO/IEC 10646:2017.

#### RM§ 2.6 String Literals

The sequence of characters of a string_literal is formed from the sequence of string_elements. (i.e graphic_characters)

#### RM§ 3.5.2 Character Types

The predefined type **Character** is a character type whose values correspond to the 256 code points of Row 00 (also known as Latin-1) of the ISO/IEC 10646:2017 Basic Multilingual Plane (BMP).  
**Wide_Character** is a character type whose values correspond to the 65536 code points of the ISO/IEC 10646:2017 Basic Multilingual Plane (BMP). The first 256 values of Wide_Character have the same character_literal or language-defined name as defined for Character.
**Wide_Wide_Character** is a character type whose values correspond to the 2147483648 code points of the ISO/IEC 10646:2017 character set. The first 65536 values of Wide_Wide_Character have the same character_literal or language-defined name as defined for Wide_Character.

#### RM§ 3.6.3 String Types

There are three predefined string types, **String**, **Wide_String**, and **Wide_Wide_String**

#### RM§ A.3.4 The Package Characters.Conversions

```Ada
package Ada.Characters.Conversions
```
>    (Character, Wide_Character, Wide_Wide_Character)<br>
>    (String, Wide_String, Wide_Wide_String)<br>

A.4 String Handling

```Ada
package Ada.Strings
package Ada.Strings.Maps
package Ada.Strings.Fixed
package Ada.Strings.Bounded
package Ada.Strings.Unbounded
package Ada.Strings.Maps.Constants
```
> all with `String`, `Wide_String`, `Wide_Wide_String` variants


A.4.9 String Hashing
> all with `String`, `Wide_String`, `Wide_Wide_String` variants

A.4.10 String Comparison
> all with `String`, `Wide_String`, `Wide_Wide_String` variants

A.4.11 String Encoding

 ```Ada
subtype UTF_String is String;
subtype UTF_8_String is String;
subtype UTF_16_Wide_String is Wide_String;
```

 ```Ada
package Ada.Strings.UTF_Encoding
```
>    UTF_String / UTF_8_String / UTF_16_Wide_String

```Ada
package Ada.Strings.UTF_Encoding.Conversions
```
>    UTF_String  <-> UTF_8_String <-> UTF_16_Wide_String

```Ada
package Ada.Strings.UTF_Encoding.Strings
```
>    Encode/Decode <-> UTF_String / UTF_8_String / UTF_16_Wide_String

```Ada
package Ada.Strings.UTF_Encoding.Wide_Strings
```
>    Encode/Decode <-> UTF_String / UTF_8_String / UTF_16_Wide_String

```Ada
package Ada.Strings.UTF_Encoding.Wide_Wide_Strings
```
>    Encode/Decode <-> UTF_String / UTF_8_String / UTF_16_Wide_String

```Ada
package Ada.Strings.Text_Buffers
```
> all with `String`, `Wide_String`, `Wide_Wide_String` variants

```Ada
package Ada.Wide_Wide_Characters.Unicode is
-- folding functions as defined by section 1 of ISO/IEC 10646:2003
function To_Lower_Case
     (U : Wide_Wide_Character) return Wide_Wide_Character;
function To_Upper_Case
     (U : Wide_Wide_Character) return Wide_Wide_Character;

package Ada.Strings.Wide_Wide_Unbounded.Wide_Wide_Text_IO is
-- with optional argument File : Ada.Wide_Wide_Text_IO.File_Type;
   function  Get_Line return Unbounded_Wide_Wide_String;
   procedure Get_Line (Item : out Unbounded_Wide_Wide_String);
   procedure Put (U : Unbounded_Wide_Wide_String);
   procedure Put_Line (U    : Unbounded_Wide_Wide_String);
```


### GNAT/GCC specific implementation

[RTFM gcc-11.3.0 RM](https://gcc.gnu.org/onlinedocs/gcc-11.3.0/gnat_rm/index.html#SEC_Contents "GNAT Reference Manual")

#### 11.2 [FORM Strings](https://gcc.gnu.org/onlinedocs/gcc-11.3.0/gnat_rm/FORM-Strings.html#FORM-Strings)

```
TEXT_TRANSLATION=[YES|NO|TEXT|BINARY|U8TEXT|WTEXT|U16TEXT]
SHARED=[YES|NO]
WCEM=[n|h|u|s|e|8|b]
ENCODING=[UTF8|8BITS]
```

 ```Ada
WC_Encoding_Letters : constant array (WC_Encoding_Method) of Character :=
     [WCEM_Hex       => 'h',
      WCEM_Upper     => 'u',
      WCEM_Shift_JIS => 's',
      WCEM_EUC       => 'e',
      WCEM_UTF8      => '8',
      WCEM_Brackets  => 'b'];
```

#### 11.5.6 [Text_IO Facilities for Unbounded Strings](https://gcc.gnu.org/onlinedocs/gcc-11.3.0/gnat_rm/Text_005fIO-Facilities-for-Unbounded-Strings.html#Text_005fIO-Facilities-for-Unbounded-Strings)

```Ada
package Ada.Strings.Unbounded.Text_IO
```
> all with `String`, `Wide_String`, `Wide_Wide_String` variants

 ```Ada
function Get_Line (File : File_Type) return Unbounded_String
```
> all with `String`, `Wide_String`, `Wide_Wide_String` variants

```Ada
procedure Put (File : File_Type; U : Unbounded_String)
```
> all with `String`, `Wide_String`, `Wide_Wide_String` variants

 ```Ada
procedure Put_Line (File : File_Type; U : Unbounded_String)
```
> all with `String`, `Wide_String`, `Wide_Wide_String` variants


### GNAT/GCC Additional Libraries

```Ada
package Ada.Wide_Characters.Unicode
package Ada.Wide_Wide_Characters.Unicode

-- Latin_1, Latin_9
package Ada.Characters.Wide_Latin_1
package Ada.Characters.Wide_Wide_Latin_1

package Ada.Characters.Wide_Latin_9
package Ada.Characters.Wide_Wide_Latin_9

-- UTF-8, UTF-32
package GNAT.UTF_32 renames System.UTF_32

package GNAT.Decode_UTF8_String
package GNAT.Encode_UTF8_String

-- Spelling_Checker
package GNAT.UTF_8_Spelling_Checker
package GNAT.Wide_Spelling_Checker
package GNAT.Wide_Wide_Spelling_Checker

-- String_Split
package GNAT.Wide_String_Split
package GNAT.Wide_Wide_String_Split

-- Unbounded Text_IO
package Ada.Strings.Wide_Unbounded.Wide_Text_IO
package Ada.Strings.Wide_Wide_Unbounded.Wide_Wide_Text_IO

-- C_Streams
package Ada.Wide_Text_IO.C_Streams
package Ada.Wide_Wide_Text_IO.C_Streams

-- Reset_Standard_Files
package Ada.Wide_Text_IO.Reset_Standard_Files
package Ada.Wide_Wide_Text_IO.Reset_Standard_Files
```
