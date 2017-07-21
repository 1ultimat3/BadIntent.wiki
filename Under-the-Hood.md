# Motivation
According to the official Parcel documentation, the content should not be serialized. However, this is exactly what BadIntent tries to solve for the most interesting parts:

https://android.googlesource.com/platform/frameworks/base/+/1a008c1/core/java/android/os/Parcel.java#54
```
 * <p class="note">Parcel is <strong>not</strong> a general-purpose
 * serialization mechanism.  This class (and the corresponding
 * {@link Parcelable} API for placing arbitrary objects into a Parcel) is
 * designed as a high-performance IPC transport.  As such, it is not
 * appropriate to place any Parcel data in to persistent storage: changes
 * in the underlying implementation of any of the data in the Parcel can
 * render older data unreadable.</p>
```

# Overview

The most crucial Android’s IPC mechanism is the Binder framework. Apps and their internal components such as services and activities are able to interact with each other through Binder. Every interaction is represented by a Binder transaction. Every transaction consists of a request and a reply. The transmitted data is bundled in a Parcel, which is part of a native and highly performant serialization scheme. In order to create a Parcel, the communicating parties are writing primitive and non-primitive values into the parcel. Afterwards, the Binder transaction is executed and the Parcel data transmitted. 

BadIntent hooks and persists all write operation, such that no native operations are performed. The delayed executions are stored in the BadIntent’s Parcel pool. Additionally, all transactions are hooked and the Parcel is sent to Burp in order to be inspected and updated. Afterwards the updated Parcel is handed over to the actual transaction routine. 


<img src="https://github.com/mateuszk87/BadIntent/blob/master/doc/img/overview.png" width="700" />



All write operations against a parcel are being intercepted and stored in a serializable format in RAM. Since various active objects cannot be serialized, such as the strong binder object,  only the reference is stored and sent to Burp. 

BadIntentAndroid uses a slightly modified NanoHTTPServer in order to expose an individual REST service for each app. In case a transaction is being intercepted (depending on the configuration of the package name and interface token) the transaction details and parcel is sent to the local REST interface. There, the parcel is being updated and the initial process retrieves a signal in order to proceed with the execution. As a result, the transaction gets executed with respect to actual Binder interaction.

The repeater functionality is implemented similarly. It is possible to repeat a transaction by sending the (updated) values to the REST service.

The HTTP request against the BadIntentAndroid REST interface is enriched with custom headers such that Burp is able to recognize it as a BadIntent request. The Burp plugin adds improved editing views, lists active apps and used interfaces. 

# REST API
REST API resources in order to interact with Binder:

| HTTP Method        | Resource           | Description  |
| ------------- |:-------------:| -----:|
| GET           |/parcel/list|gets all ids from the parcel pool|
| GET           |/parcel/<parcel_id>|    retrieves current parcel data|
| POST          |/parcel/<parcel_id>| updates and writes parcel data to Binder|
| GET           |/info              |information about the app (package name, used interfaces)|
| PUT           |/log               |log information target (no action)|
