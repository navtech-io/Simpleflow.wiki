```csharp
 string script = @"
                    let d = $GetCurrentDate()
                    message d
                ";

var output = SimpleflowEngine.Run(script, 
                                  new object(), 
                                  new FlowContextOptions
                                      {
                                        AllowFunctions = new string[] { "GetCurrentDateTime" }
                                      });

```