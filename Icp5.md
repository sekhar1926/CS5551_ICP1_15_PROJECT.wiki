# ASE - In Class Programming 5

Name       :  Adisekhar Raju Uppalapati

class Id   :  55

mail Id    :  auc2b@mail.umkc.edu

Partner Id :  54

Partner mail Id : vtpr9@mail.umkc.edu

Partner Name : venkata siva sai ram torlikonda

Partner's Wiki Page:[https://github.com/sairamtorlikonda/CS5551_project/wiki/icp5](https://github.com/sairamtorlikonda/CS5551_project/wiki/icp5)

Requirements:
To Modify the MyMapsActivity class to display user’s current location with a marker on the mapalong with coordinate details (lat,long)

source url:[https://github.com/sekhar1926/CS5551_ICP1_15_PROJECT/tree/master/Icp5/source](https://github.com/sekhar1926/CS5551_ICP1_15_PROJECT/tree/master/Icp5/source)

# code Explanation

1.Created Api key using google developer platform which will be used for our location application

![https://github.com/sekhar1926/CS5551_ICP1_15_PROJECT/blob/master/Icp5/documentation/Screenshot%20(102).png?raw=true](https://github.com/sekhar1926/CS5551_ICP1_15_PROJECT/blob/master/Icp5/documentation/Screenshot%20(102).png?raw=true)

2.changed Api key in strings.xml file which replaces in AndroidManifest.xml

3.Screenshot shows mapsactivity code and output

![https://github.com/sekhar1926/CS5551_ICP1_15_PROJECT/blob/master/Icp5/documentation/Screenshot%20(103).png?raw=true](https://github.com/sekhar1926/CS5551_ICP1_15_PROJECT/blob/master/Icp5/documentation/Screenshot%20(103).png?raw=true)

**Below code shows how to get current location of device and displays google marker title(i.e, lat and long)**

` public void onMapReady (GoogleMap googleMap){

        if (checkSelfPermission(Manifest.permission.ACCESS_FINE_LOCATION) == PackageManager.PERMISSION_GRANTED) {
            LocationManager lm = (LocationManager) getSystemService(Context.LOCATION_SERVICE);
            Location current = lm.getLastKnownLocation(LocationManager.GPS_PROVIDER);
            if (current != null) {
                LatLng coordinates = new LatLng(current.getLatitude(), current.getLongitude());
                googleMap.addMarker(new MarkerOptions().position(coordinates)
                        .title("Latitude :"+current.getLatitude()+" , Longitude :"+current.getLongitude()));
                googleMap.moveCamera(CameraUpdateFactory.newLatLng(coordinates));
            }
        }
        }`
