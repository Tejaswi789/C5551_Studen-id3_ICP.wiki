Class id:3

Name :Tejaswi Ayyadapu

### Problem statement :

1.Modify the MyMapsActivity class to display user’s current location with a marker on the map along with coordinate details (lat,long)

2.User's current location should be displayed on map along with Lat and Long details

### Objective:

To get the current location of the current user and display the latitude and longitude.

### Approach:

**Displayed the current location :**

 private void getDeviceLocation() {
        /*
         * Get the best and most recent location of the device, which may be null in rare
         * cases when a location is not available.
         */
        try {
            if (mLocationPermissionGranted) {
                Task<Location> locationResult = mFusedLocationProviderClient.getLastLocation();
                locationResult.addOnCompleteListener(this, new OnCompleteListener<Location>() {
                    @Override
                    public void onComplete(@NonNull Task<Location> task) {
                        if (task.isSuccessful()) {
                            mLastKnownLocation = task.getResult();
                            mMap.moveCamera(CameraUpdateFactory.newLatLngZoom(
                                    new LatLng(mLastKnownLocation.getLatitude(),
                                            mLastKnownLocation.getLongitude()), DEFAULT_ZOOM));

                        } else {
                            Log.d(TAG, "Current location is null. Using defaults.");
                            Log.e(TAG, "Exception: %s", task.getException());
                            mMap.moveCamera(CameraUpdateFactory
                                    .newLatLngZoom(mDefaultLocation, DEFAULT_ZOOM));
                            mMap.getUiSettings().setMyLocationButtonEnabled(false);
                        }
                    }
                });
            }
        } catch (SecurityException e)  {
            Log.e("Exception: %s", e.getMessage());
        }
    }




**Adding marker for current location**



public void onLocationChanged(Location location) {
        // GPS may be turned off
        if (location == null) {
            return;
        }

        // Report to the UI that the location was updated
        LatLng userLoc = new LatLng(location.getLatitude(), location.getLongitude());
        mCurrentLocation = location;
        String msg = "Your Location: " +
                Double.toString(location.getLatitude()) + "," +
                Double.toString(location.getLongitude());
        Toast.makeText(this, msg, Toast.LENGTH_SHORT).show();
        map.addMarker(new MarkerOptions().position(userLoc).title("Your Location"))
                .showInfoWindow();
    }



Outputs:

![](https://github.com/Tejaswi789/C5551_Studen-id3_ICP/blob/master/ICP_5/Documentation/UI1.PNG)





![](https://github.com/Tejaswi789/C5551_Studen-id3_ICP/blob/master/ICP_5/Documentation/Capture2.PNG)
