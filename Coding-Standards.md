# Coding Standards for Battleship

**Camel Casing**
- Use camel casing for method arguments and local variables
Example: clearScreen, addPlayer, removeItem

**Pascal Casing**
- Use pascal casing for class names and method names
Example: DeletePlayer, MoveObject

**Hungarian Notation**
- Do not use hungarian notation or any other type of identification in identifiers
Example: 
**//correct**
int counter;
string name;

**//avoid**
int iCounter;
string strName;

**Screaming Caps**
- Do not use screaming caps for constants or readonly variable
Example:
**//correct**
public static const string ShippingType = "DropShip";

**//avoid**
public static const string SHIPPINGTYPE = "DropShip";

**Abbreviations**
- Avoid using abbreviations
Example:
**//correct**
UserGroup userGroup;
Assignment employeeAssignment;

**//avoid**
UserGroup usrGrp;
Assignment empAss;

**Use Pascal Casing for Abbreviations**
-Do use pascal casing for abbreviations 3 characters or more
Example:
HtmlHelper htmlHelper;
FtpTransfer ftpTransfer;
UIControl uiControl;

**Underscores**
-Do not use underscores in identifiers. Exception: you can prefix private static variables with an underscore.
Example: 
**//correct**
public DateTime clientAppointment;

**//avoid**
public DateTime client_Appointment;

**//Exception**
private DateTime _clientAppointment;

**Predefined Type Names**
- Do use predefined type names instead of system type names like Int16, Single, UInt64, etc
Example:
**//Correct**
string firstName;
int lastIndex;

**//avoid**
String firstName;
Int32 lastIndex;

**Noun or Noun Phrases**
- Do use noun or noun phrases to name a class
Example:
**public class Employee{}**
**public class BusinessLocation{}**

**Interfaces**
- Do use prefix interfaces with the letter I. Interfaces names are noun or adjectives.
Example:
**public interface IShape{}**
**public interface IShapeCollection**

**Alignment**
- Do vertically align curly brackets.
Example:
class Program
{
      static void Main(string[] args)
      {
      }
}

