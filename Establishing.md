This doesn't document the fields of all the needed packets, but it gives a high-level overview.

# Establishing a connection

## Querying the port mapper

This isn't essential, but useful as I believe ports can be reassigned by the server, and the port mapper is a good way to ensure that the server is up.

The port mapper is a service that simply matches server names to their ports. You give it a string, it returns a status code and the port number as a big-endian ushort. Names generally start with "as-" and end with "-s" for the TLS version.

# Establishing a connection

## TLS

This works like a normal TLS connection, if you use it.

## Reading and writing packets

As TCP is a simple availability protocol, you need to worry about data structure yourself. [Packets](Packet) encapsulate said data. Because TCP doesn't concern itself with length of data, you need to ensure that the packets you write have the length values, and you should read the 4-byte length integer first; then read the rest of the data.

You want a "correlation ID" to write with packets to ensure that they belong together for writing to a service.

# Starting a service

## Signon

First, the signon service is talked to for a server. This is done on a different port, with a different correlation ID. This is done to get the needed information to talk with services, like [CCSIDs](Globalization) and password support. After this is done once, you shouldn't need to do it again for further connections.

On the signon service, a seed exchange is done. This contains the "data stream level" (version) of the client, and some entropy used by the client. The server responds with some its entropy, its version, and the "password level" which determines how the client hashes a password, if successful. If not, there's a non-zero return code given.

After the seed exchange, the username is given as well a [hashed password](Passwords), done with an IV, username, and seeds. (Username is 10 upper-case EBCIDIC bytes padded with spaces. Passwords are the same for DES, whereas the length and casing restriction is lifted for SHA1 passwords.) This is done in either DES or SHA1; though I believe Kerberos is also possible. Generally, most installs are using DES. Like with seed exchange, a return code is given as well as useful information like the [CCSID](Globalization).

## Starting the service

Now we can talk to the service itself; though with a catch: we need to go through said signon again, but over the service's port.

The seed exchange is simpler, but still done. There's a parameter for the service's ID.

The password hash passing is done too, in the same manner as the signon auth and the service ID for the server start seed exchange. Some data is returned.

Finally, you can now talk to your service. The services themselves will often do an "attributes exchange" first, but this is within the purview of each protocol.