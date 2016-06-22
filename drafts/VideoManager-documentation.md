# VideoManager API Standards

All of the routes declared in this page are accesible using the path /video/v1/[url]

Go see our [REST API Standards](https://github.com/sevaivanov/ring-api/wiki/REST-API-Standards)

## URL

### devices

#### C++ Declaration
Returns a list of the detected v4l2 devices
```c++ 
std::vector<std::string> getDeviceList();
```

#### REST Request

| METHOD | URL     |
|--------|---------|
|GET     | devices |

#### Response
    {
      // TODO
    }
    
### capabilities/[device]

#### C++ Declaration
Returns a map of map of array of strings, containing the capabilities (channel, size, rate) of a device
```c++ 
std::map<std::string, std::map<std::string, std::vector<std::string>>> getCapabilities(const std::string& name);
```

#### REST Request

| METHOD | URL     |
|--------|---------|
|GET     | capabilities/[device] |

#### Response
    {
      // TODO
    }

### settings/[device]

#### C++ Declaration
Returns a map of settings for the given device name
```c++ 
std::map<std::string, std::string> getSettings(const std::string& name);
```

#### REST Request

| METHOD | URL     |
|--------|---------|
|GET     | settings/[device] |
|POST 	 | settings/[device] |

#### POST Request 
    {
      // TODO
    }

#### Response
    {
      // TODO
    }

### settings/[device]

#### C++ Declarations
Returns a map of settings for the given device name
```c++ 
std::map<std::string, std::string> getSettings(const std::string& name);
```

Set the preferred settings for a given device name
```c++ 
void applySettings(const std::string& name, const std::map<std::string, std::string>& settings);
```
#### REST Request

| METHOD | URL     |
|--------|---------|
|GET     | settings/[device] |
|POST 	 | settings/[device] |

#### POST Request 
    {
      // TODO
    }

#### Response
    {
      // TODO
    }

### default/[device]

#### C++ Declarations
Returns the device used by default by the daemon
```c++ 
std::string getDefaultDevice();
```

Set a default device for the daemon to use
```c++ 
void setDefaultDevice(const std::string& dev);
```
#### REST Request

| METHOD | URL     |
|--------|---------|
|GET     | default |
|POST 	 | default |

#### POST Request 
    {
      "device" : "deviceName"
    }

#### Response
    {
      // TODO
    }

### camera/[device]

#### C++ Declarations
Starts the video camera, which renders the active v4l2 device's video.
```c++ 
void startCamera();
```
Stop the video camera
```c++ 
void stopCamera();    
```

Returns true if the camera has already started, false otherwise
```c++
bool hasCameraStarted();
```

#### REST Request

| METHOD | URL     |
|--------|---------|
|GET 	 | camera  |
|POST 	 | camera  |

#### POST Request 
    {
      "status" : bool
    }

#### Response
    {
      // TODO
    }

### switchInput/[resource]

#### C++ Declarations
A media resource locator (MRL). Currently, the following are supported:

 * camera://DEVICE
 * display://DISPLAY_NAME[ WIDTHxHEIGHT]
 * file://IMAGE_PATH

Returns true if the input stream was successfully changed, false otherwise
```c++ 
bool switchInput(const std::string& resource);  
```

#### REST Request

| METHOD | URL     |
|--------|---------|
|GET 	 | switchInput/[resource]  |

#### Response
    {
      "status" : bool
    }