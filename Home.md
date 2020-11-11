# HoloSharp Documentation

## Introduction
HoloSharp is a wrapper for the HoloTools API. It is meant to be an easy way to retrieve data from the API without the hassle of dealing with all the JSON. The library features many useful features in order to accomplish this task, and this documentation will go through everything you need to know about HoloSharp.

## Getting Started
If you haven't already, install the HoloSharp library via NuGet. Once you have the library installed, you can create a HoloClient object, which allows you to access all of the HoloSharp functions. An easy way to do this is to declare it globally, so you can access it from anywhere you need to without having to redeclare it. The HoloClient has its own HttpClient, so you don't have to worry about handling web requests or parsing the JSON, everything is handled by the wrapper.
```csharp
public static HoloClient() client = new HoloClient();

public void DoThings() {
     VTuber vtuber = client.GetChannelByName("Gawr Gura");
     // Do stuff with VTuber data ... 
```
## Further Information
If you need in depth information regarding HoloSharp, you can view it in the other documentation pages.
```

