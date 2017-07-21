# Under the Hood

## Motivation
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

## Overview

The most crucial Android’s IPC mechanism is the Binder framework. Apps and their internal components such as services and activities are able to interact with each other through Binder. Every interaction is represented by a Binder transaction. Every transaction consists of a request and a reply. The transmitted data is bundled in a Parcel, which is part of a native and highly performant serialization scheme. In order to create a Parcel, the communicating parties are writing primitive and non-primitive values into the parcel. Afterwards, the Binder transaction is executed and the Parcel data transmitted. 


<img src="https://github.com/mateuszk87/BadIntent/blob/master/doc/img/overview.png" width="500" />

BadIntent hooks and persists all write operation, such that no native operations are performed. The delayed executions are stored in the BadIntent’s Parcel pool. Additionally, all transactions are hooked and the Parcel is sent to Burp in order to be inspected and updated. Afterwards the updated Parcel is handed over to the actual transaction routine. 


