## What is Geolocation?

Identifying the geographic location of a user or computing device  

Common sources of location info:

- network routing addresses or
- internal GPS devices

The API itself is agnostic of the underlying location information sources, and no guarantee is given that the API returns the device's actual location.


## W3C Geolocation standard

Applications that want to perform geolocation 
- must support the [W3C Geolocation standard](http://dev.w3.org/geo/api/spec-source.html). 
- Use `navigator.geolocation` property, to determine the user's location through the W3C.

If an end user [grants permission](https://www.w3.org/TR/geolocation/#dfn-checking-permission), the Geolocation API:

- Provides location data as latitude, longitude, altitude, speed, and heading, as well as the accuracy of the acquired location data, and the approximate time for when the position was acquired via the [GeolocationPosition](https://www.w3.org/TR/geolocation/#dom-geolocationposition)  interface.
- Supports "one-shot" position updates via the [getCurrentPosition](https://www.w3.org/TR/geolocation/#dom-geolocation-getcurrentposition) method and the ability to receive updates for when the position of the hosting device significantly changes via the [watchPosition](https://www.w3.org/TR/geolocation/#dom-geolocation-watchposition) method.
- > Using the [PositionOptions](https://www.w3.org/TR/geolocation/#dom-positionoptions)'s [maximumAge](https://www.w3.org/TR/geolocation/#dom-positionoptions-maximumage), allows an application to request a cached position whose age is no greater than a specified value (only the last position is cached).
- > Provides a way for the application to receive updates about errors, as a [GeolocationPositionError](https://www.w3.org/TR/geolocation/#dom-geolocationpositionerror), that have occurred while [acquiring a position](https://www.w3.org/TR/geolocation/#dfn-acquire-a-position).
- > And through [enableHighAccuracy](https://www.w3.org/TR/geolocation/#dom-positionoptions-enablehighaccuracy), supports requesting "high accuracy" position data, though the request can be ignored by the user agent.

## Privacy

### User consent

The Geolocation API requires **express permission** from an end-user before any location data is shared with a web application. 

- This requirement is enforced by the [check permission](https://www.w3.org/TR/geolocation/#dfn-checking-permission) steps on which the [getCurrentPosition](https://www.w3.org/TR/geolocation/#dom-geolocation-getcurrentposition) and [watchPosition](https://www.w3.org/TR/geolocation/#dom-geolocation-watchposition) methods rely.

An end-user will generally give express permission through a user interface, 

- Present a range of permission lifetimes that the end-user can choose from.
- Express the user that range of permission is until logout and set it like that behind.
    

### Privacy of location info

- Only request position information when necessary,
- Only use the location information for the task for which it was provided to them.
- Recipients ought to `dispose of` location information `once` that `task is completed`,
    - unless expressly permitted to retain it by the user.
- Take measures to protect this info `against unauthorized access.`
    - If location information is stored, users need to be allowed to `update` and `delete` this information.
    - Use Encryption
- Recipients ought to clearly and conspicuously disclose the fact that
    - they are collecting location data,
    - the purpose for the collection,
    - how long the data is retained,
    - how the data is secured,
    - how the data is shared if it is shared,
    - how users can access, update and delete the data,
    - and any other exceptions.
    

### **Checking permission to use the API**

When checking permission to use the API, a user agent *MAY* suggest time-based permission lifetimes, such as "24 hours", "1 week", or choose to remember the permission grant indefinitely. 

However, it is *RECOMMENDED* that a user agent prioritize `restricting` the `permission lifetime` to `a single session:` 

This can be, for example, until the realm is destroyed, the end-user navigates away from the origin, or the relevant browser tab is closed.

- We can do this as until the logout. or until access token expires

![image](https://user-images.githubusercontent.com/49765256/201535406-20d3d20c-349e-4067-8993-68e8f37de671.png)


## Example Usage
``` js
 function success(position) {
    const latitude  = position.coords.latitude;
    const longitude = position.coords.longitude;

    status.textContent = '';
    mapLink.href = `https://www.openstreetmap.org/#map=18/${latitude}/${longitude}`;
    mapLink.textContent = `Latitude: ${latitude} °, Longitude: ${longitude} °`;
  }
function error() {
    status.textContent = 'Unable to retrieve your location';
  }

function geoFindMe() {

  const status = document.querySelector('#status');
  const mapLink = document.querySelector('#map-link');

  mapLink.href = '';
  mapLink.textContent = '';

  if (!navigator.geolocation) {
    status.textContent = 'Geolocation is not supported by your browser';
  } else {
    status.textContent = 'Locating…';
    navigator.geolocation.getCurrentPosition(success, error);
  }
}

document.querySelector('#find-me').addEventListener('click', geoFindMe);
```

### `Sources`
  - https://www.w3.org/TR/geolocation/](https://www.w3.org/TR/geolocation/
  - https://developers.google.com/maps/documentation/geolocation/overview
  - https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API/Using_the_Geolocation_API
