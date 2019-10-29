
   * [Launch](#Launch)
   * [HTTP Communication](#HTTP-Communication)
   * [HTTPS Communication](#HTTPS-Communication)
   * [TCP Binary Communication](#TCP-Binary-Communication)
   * [Filtering](#Filtering)
   * [Forwarding](#Forwarding)
      * [Simple Forwarding](#Simple-Forwarding)
      * [Forwarding Using Resender](#Forwarding-Using-Resender)
   * [Get Diff](#Get-Diff)
   * [Forwarding with DNS Overwrite](#Forwarding-with-DNS-Overwrite)
      * [What is DNS Overwrite?](#What-is-DNS-Overwrite?)
      * [Using DNS Overwrite](#Using-DNS-Overwrite)

# Launch

Click on <img src="https://user-images.githubusercontent.com/1781263/65937231-380bd580-e45a-11e9-845e-545e3e8836e9.png" width="7%">.

The following dialogue box will appear.

<img src="https://user-images.githubusercontent.com/1781263/67743953-8618f680-fa63-11e9-8978-a47a5da13ba9.png" width="80%">

Select `No` to clear all previous packet data and launch in an initialized state, and select `Yes` to keep previous packet data and launch. (Even if you decide to keep previous packet data, you can clear it later through the right click menu)

PacketProxy will launch.

<img src="https://user-images.githubusercontent.com/1781263/67743997-b2347780-fa63-11e9-9e93-ac08c8b53b82.png" width="100%">

# HTTP Communication

Open the `Options` tab, and add the following settings to `Listen Ports`.

<img src="https://user-images.githubusercontent.com/1781263/67744115-f758a980-fa63-11e9-894c-0886948458a0.png" width="80%">

Through these settings, we launch the proxy server at the 8080 port of the local host.

The browser is set to send proxy signals to the 8080 port of the local host. Access `http://example.com` from your browser.

You should be able to see HTTP communication in PacketProxy.

<img src="https://user-images.githubusercontent.com/1781263/65937382-ad77a600-e45a-11e9-8c41-8544e7893390.png" width="100%">


# HTTPS Communication
First, we need to add the PacketProxy CA certificate to the trusted certificate list managed by the OS through the following steps.

1. Export the PacketProxy CA certificate. This is at the bottom of the PacketProxy `Options` tab.
    <img src="https://user-images.githubusercontent.com/1781263/67744199-3424a080-fa64-11e9-99c5-8222edcc4a14.png" width="100%">
2. Install the exported PacketProxy CA certificate in the CA certificate list managed by the OS.

Once the CA certificate has been installed, set up `Listen Ports` in the `Options` tab, just as for HTTP Communication.

Once the proxy settings are complete, go to `https://example.com` from your browser.

You should be able to see HTTPS communication in PacketProxy.

<img src="https://user-images.githubusercontent.com/1781263/65937471-f4659b80-e45a-11e9-82b9-33e05e71e7d1.png" width="100%">


# TCP Binary Communication

PacketProxy can be used to see TCP binary communication like Telnet.

Set up the localhost 8888 port as a simple Telnet server.
```sh
$ nc -k -l 8888
```

Register this server in the `Servers` setting under the PacketProxy `Options` tab.

<img src="https://user-images.githubusercontent.com/1781263/67744360-9da4af00-fa64-11e9-9961-ca3249bc565e.png" width="80%">

`Sample`, which was designated as the `Encode Module`, is simply a sample that does not do any processing.
Register a port in the `Listen Ports` setting under the PacketProxy `Options` tab.

<img src="https://user-images.githubusercontent.com/1781263/67744444-e2c8e100-fa64-11e9-9a29-c59dfbc89019.png" width="80%">

By using `FORWARDER` as the `Type`, packets that arrive at the 7777 port can be forwarded to the forwarding server (localhost 8888 port) without any extra work.

The final `Options` settings looks like this.

<img src="https://user-images.githubusercontent.com/1781263/67744511-0f7cf880-fa65-11e9-9db2-56e66b989c45.png" width="100%">

Once everything is ready, access the localhost 7777 on telnet and type `hello`.
```sh
$ telnet -4 localhost 7777
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.
hello
```

You should now be able to see TCP binary communication in PacketProxy.

<img src="https://user-images.githubusercontent.com/1781263/65937587-50302480-e45b-11e9-890e-76f1a597c5ad.png" width="100%">


# Filtering
Packets shown on the History page can be filtered by column and full text search.

For convenience, requests and responses are managed to form pairs, so if one is matched, then the other is also matched.

Try accessing example.com, google.com, and github.com to see how the filter works.

<img src="https://user-images.githubusercontent.com/1781263/65937632-72c23d80-e45b-11e9-9426-dec7c3c56220.png" width="100%">

A large number of packets are shown, and this is hard to read. Let’s look at just google.

<img src="https://user-images.githubusercontent.com/1781263/65937656-87063a80-e45b-11e9-9245-23ba3cb2bdf8.png" width="100%">

Now only packets with the keyword google in the request column are shown.

There are many other filters, including the examples below.

- `request == google || request == github`
  - Includes google or github
- `request == google && type == image`
  - google, and the type is image
- `request == google && full_text == secret`
  - google, and secret included in data

The following are options to use for the column name.
```
id, request, response, length, client_ip, client_port, server_ip, server_port,
time, resend, modified, type, encode, group
```

The following can be used for full text search.
```
full_text
```

# Forwarding
## Simple Forwarding

You can forward packets by selecting the packet you want to forward from the history screen, and clicking `send` on the bottom of the page. Alternatively, you can select `send` from the right click menu.

## Forwarding Using Resender

First select the packet you want to forward from the history screen, then click the `send to resender` button on the bottom of the page to copy the packet to the `Resender` tab.

The copied packet in the `Resender` tab looks like this.

<img src="https://user-images.githubusercontent.com/1781263/65937679-9be2ce00-e45b-11e9-8732-955a6f81e487.png" width="100%">

Edit the packet as necessary, and select send on the bottom of the page to forward.

# Get Diff
Using Diff, you can see the difference between two packets.

First select one packet from the history screen, mark with `mark as orig` from the bottom of the page, then select the second packet from the history screen and mark with `diff!` to open the Diff screen.

<img src="https://user-images.githubusercontent.com/1781263/65937709-b9179c80-e45b-11e9-9301-ad84e2386146.png" width="100%">

Checking the box for `Character based` will allow you to see the diff on a character basis.

# Forwarding with DNS Overwrite

## What is DNS Overwrite?

When using PacketProxy to look at smartphone app communications, if the app looks at the proxy settings and goes through a proxy, then you can simply set the PC with PacketProxy enabled as your proxy. Pretty simple.

However, if the app ignores the proxy settings and directly communicates with the server, then you cannot see the communication.

For that instance, you can use the PacketProxy DNS Overwrite function to allow you to see the communication. 

## Using DNS Overwrite

Let’s use the DNS overwrite function in our communication with https://example.com without using a proxy.

1. Set up `example.com server` in `Server` under the `Options` tab
    - Make sure to check `Include DNS spoofing`
    <img src="https://user-images.githubusercontent.com/1781263/67744602-5a970b80-fa65-11e9-9a11-dee9132fd06d.png" width="80%">

2. Set up a Listen Port in `Listen Ports` under the `Options` tab
    - By designating SSL_TRANSPARENCY_PROXY under Type, you can get the SNI field of the SSL packets that arrive at the 443 port from the server and forward the packets. 
    <img src="https://user-images.githubusercontent.com/1781263/67744674-887c5000-fa65-11e9-8463-2a79eb4c9ad0.png" width="80%">

3. Launch DNS server
    - Check `Launch private DNS server`
    <img src="https://user-images.githubusercontent.com/1781263/67744780-c37e8380-fa65-11e9-93b1-c8484031dd86.png" width="100%">

3. Final settings look like this
    <img src="https://user-images.githubusercontent.com/1781263/67744809-e315ac00-fa65-11e9-8662-bf2e9a6eb6a6.png" width="100%">

4. In the smartphone network settings, designate the PC operating PacketProxy as the DNS server
    - To avoid accidental proxy communication, make sure that Proxy is set to “None.”

5. Access `https://example.com` on your smartphone browser
    - DNS overwriting enables you to see the `example.com` communication.
    <img src="https://user-images.githubusercontent.com/1781263/65937871-2a574f80-e45c-11e9-9e81-176776041cbb.png" width="100%">
