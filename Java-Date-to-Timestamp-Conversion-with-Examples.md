
# Introduction

In Java programming, converting a Date object into a Timestamp is a common requirement when working with databases, applications, and date-time operations. Java provides different classes and methods to handle dates and timestamps.

The java.util.Date class represents a specific point in time, while the java.sql.Timestamp class is commonly used to store date and time information in SQL databases.

Java provides several ways to convert Date to Timestamp, including the Timestamp constructor and the Timestamp.from() method.

In this article, we will learn how to convert [Date to Timestamp](https://www.tpointtech.com/java-date-to-timestamp) in Java with different methods, practical examples, and outputs.

**What Is Date in Java?**

In Java, the java.util.Date class represents a specific instant in time, measured in milliseconds since January 1, 1970, 00:00:00 UTC.

It stores both date and time information.

Example:

import java.util.Date;

public class DateExample {
    public static void main(String[] args) {
        Date date = new Date();

        System.out.println("Current Date: " + date);
    }
}

Output:

Current Date: Thu Nov 05 12:00:00 IST 2026

Note: The displayed date and time depend on the system clock and time zone.

What Is Timestamp in Java?

In Java, the java.sql.Timestamp class represents date and time information with nanosecond precision.

It is commonly used when working with SQL databases and storing timestamp values.

A Timestamp represents an instant in time and provides additional fractional-second precision compared with the traditional Date class.

Example:

import java.sql.Timestamp;

public class TimestampExample {
    public static void main(String[] args) {
        Timestamp timestamp = new Timestamp(System.currentTimeMillis());

        System.out.println("Current Timestamp: " + timestamp);
    }
}

Output:

Current Timestamp: 2026-11-05 12:00:00.123456789

Note: The output is illustrative. The actual timestamp depends on the system clock.

**How to Convert Date to Timestamp in Java?**

Java provides different methods to convert a Date object into a Timestamp object.

The commonly used approaches are:

Using the Timestamp Constructor

Using the Timestamp.from() Method

Using the toInstant() Method

Formatting Timestamp Using SimpleDateFormat

Let's understand these methods with examples.

**1. Using the Timestamp Constructor**

The simplest way to convert a Date object into a Timestamp is by using the constructor of the java.sql.Timestamp class.

The constructor accepts a long value representing milliseconds since the Unix epoch.

We can obtain this value using the getTime() method of the Date class.

Syntax:

Timestamp timestamp = new Timestamp(date.getTime());

Example:

import java.sql.Timestamp;
import java.util.Date;

public class DateToTimestamp {
    public static void main(String[] args) {
        Date date = new Date();

        Timestamp timestamp = new Timestamp(date.getTime());

        System.out.println("Date: " + date);
        System.out.println("Timestamp: " + timestamp);
    }
}

Output:

Date: Thu Nov 05 12:00:00 IST 2026
Timestamp: 2026-11-05 12:00:00.0

Note: The output is illustrative and will vary depending on the execution time.

Explanation:

We import the java.sql.Timestamp and java.util.Date classes.

We create a Date object using the new Date() constructor.

The getTime() method returns the time in milliseconds.

The Timestamp constructor accepts this millisecond value.

The converted Timestamp is stored in the timestamp variable.

Finally, both Date and Timestamp values are displayed.

**2. Using the Timestamp.from() Method**

Java 8 introduced the modern Date and Time API through the java.time package.

The Timestamp.from() method can convert an Instant object into a Timestamp object.

We can use the toInstant() method of the Date class to obtain an Instant.

Syntax:

Timestamp timestamp = Timestamp.from(date.toInstant());

Example:

import java.util.Date;
import java.sql.Timestamp;

public class DateToTimestamp {
    public static void main(String[] args) {
        Date date = new Date();

        Timestamp timestamp = Timestamp.from(date.toInstant());

        System.out.println("Date: " + date);
        System.out.println("Timestamp: " + timestamp);
    }
}

Output:

Date: Thu Nov 05 12:00:00 IST 2026
Timestamp: 2026-11-05 12:00:00.0

Note: The output is illustrative.

Explanation:

We create a Date object using the Date constructor.

The toInstant() method converts the Date object into an Instant.

The Timestamp.from() method converts the Instant into a Timestamp.

The resulting Timestamp is stored in the timestamp variable.

Finally, the program displays the converted value.

**3. Using the toInstant() Method**

The toInstant() method is available in the Date class from Java 8 onward. It converts a Date object into an Instant representing the same point in time.

We can then use the Timestamp.from() method to create a Timestamp object.

Example:

import java.time.Instant;
import java.sql.Timestamp;
import java.util.Date;

public class DateToTimestamp {
    public static void main(String[] args) {
        Date date = new Date();

        Instant instant = date.toInstant();

        Timestamp timestamp = Timestamp.from(instant);

        System.out.println("Instant: " + instant);
        System.out.println("Timestamp: " + timestamp);
    }
}

Output:

Instant: 2026-11-05T06:30:00Z
Timestamp: 2026-11-05 12:00:00.0

Note: The output is illustrative and assumes the IST time zone.

Explanation:

We create a Date object.

The toInstant() method converts the Date into an Instant.

The Instant represents the same point in time using the UTC time standard.

The Timestamp.from() method converts the Instant into a Timestamp.

Finally, both values are printed.

**4. Formatting Timestamp Using SimpleDateFormat**

Sometimes, we need to display a Timestamp in a particular date and time format.

Java provides the SimpleDateFormat class to format date and time values.

For example, we can display a Timestamp without milliseconds.

Example:

import java.sql.Timestamp;
import java.util.Date;
import java.text.SimpleDateFormat;

public class DateToTimestamp {
    public static void main(String[] args) {
        Date date = new Date();

        Timestamp timestamp = new Timestamp(date.getTime());

        SimpleDateFormat formatter =
            new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");

        String formattedDate = formatter.format(timestamp);

        System.out.println("Formatted Timestamp: " + formattedDate);
    }
}

Output:

Formatted Timestamp: 2026-11-05 12:00:00

Note: The output is illustrative.

Explanation:

We create a Date object using the Date constructor.

The Timestamp constructor converts the Date into a Timestamp.

We create a SimpleDateFormat object with the required date pattern.

The format() method converts the Timestamp into a formatted String.

Finally, the formatted value is displayed.

Note: Formatting changes the textual representation of a Timestamp. It does not change the underlying Timestamp value.

**Advantages of Converting Date to Timestamp in Java**

Database Operations: Makes it easier to work with SQL timestamp columns.

Precise Time Representation: Supports nanosecond precision.

Date-Time Handling: Helps manage date and time values in Java applications.

Java API Compatibility: Supports integration with Java SQL APIs.

Flexible Formatting: Allows timestamps to be displayed in different formats.

**Conclusion**

Converting Date to Timestamp in Java is a useful operation when working with databases and date-time applications. Java provides different approaches, including the Timestamp constructor and the Timestamp.from() method.

The new Timestamp(date.getTime()) approach is simple and commonly used for converting a Date object into a Timestamp. Java 8 also provides the modern toInstant() method, which can be combined with Timestamp.from().

Understanding these methods helps developers handle date and time values more effectively in Java applications.