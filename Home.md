# DDoS Protection API Reference
The DDoS Protection library provides a set of classes and methods for enhancing protection against Distributed Denial-of-Service (DDoS) attacks. This API reference guide outlines the available classes, their methods, and their functionality.

## Classes
DdosProtection
The main class of the DDoS Protection library.

## Methods
isAllowed(String ipAddress, String userInput): boolean: Checks if the given IP address is allowed based on the specified user input. Returns true if the IP address is allowed, and false otherwise.
Logger
A utility class for logging events related to DDoS protection.

## Methods
logAccess(String ipAddress, boolean isAllowed): Logs the access event for the specified IP address. Takes the IP address and a boolean flag indicating whether the IP address is allowed or not.
IpAddressValidator
A utility class for validating IP addresses.

## Methods
isValid(String ipAddress): boolean: Validates the given IP address. Returns true if the IP address is valid, and false otherwise.
## Usage Example
```java
DdosProtection ddosProtection = new DdosProtection();

// Example IP addresses
String ipAddress1 = "192.168.0.1";
String ipAddress2 = "192.168.0.2";

IpAddressValidator ipAddressValidator = new IpAddressValidator();

if (ipAddressValidator.isValid(ipAddress1)) {
    boolean isAllowed1 = ddosProtection.isAllowed(ipAddress1, "userInput1");
    Logger.logAccess(ipAddress1, isAllowed1);
}

if (ipAddressValidator.isValid(ipAddress2)) {
    boolean isAllowed2 = ddosProtection.isAllowed(ipAddress2, "userInput2");
    Logger.logAccess(ipAddress2, isAllowed2);
}
```
This example demonstrates how to use the DdosProtection class to check if an IP address is allowed based on user input. The IpAddressValidator class is used to validate the IP address, and the Logger class is used to log the access events.

Feel free to customize and expand this API reference according to the specific classes, methods, and functionality of your DDoS Protection library. Include any additional information, parameters, or return types as necessary.