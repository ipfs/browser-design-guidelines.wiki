# Interview-T
21 Nov 2019

## Summary
T is working on cryptography and protocol level development.

## Key findings
- Things with security and encryptions should be mostly transparent to the user. It should be secret and quick
- The lock is in a lot of unnecessary places even though there is no exchange data or info and this can be misleading
- The Web getting more and more encrypted in general
- P2P for most people is a layer on top of the Internet, just like Tor, and would not give you the same security as Tor but more decentralised. This is good and bad.
- A company that wants to make P2P cool needs to think about what is the selling point to the user. People shouldn’t have to get it, it should be just good and usable. But if you need to differentiate yourself in the market and it’s complicated what you’re doing, how do you sell that?
- P2P is just content delivery, it should just work.

## Interview notes

- Actually deep down in cryptography working on TLS and HTTPS encryption between browser and website for 4-5 years
- Working on crypto libraries
- Started at Mozilla years ago working on lots of time UI features
- He implemented features such as the dialog when the user clicks the lock icon
- Didn’t think about URL and how could work
- Basically encryption is data that isn’t intercepted
- It should work secretly and quickly
- Things with security and encryptions should be mostly transparent to the user
- The lock icon has changed quite a bit, it is more ubiquitous now. Before you would see it only when you shopped online.
- Google these days is trying to make it the default 
- The lock is in a lot of unnecessary places as well, such as the New York Times even these days has it but just reading it even though there is no exchange data or info.
- Lets Encrypt is an organisation that gives free certificate for your domain that gives you the padlock icon. This is big change because it used to be expensive.
- Web getting more and more encrypted in general
- For instance, why it’s good, if looking at WebMD and looking don’t want to reveal to ISP - they don’t know which URL I was at but know the domain
- Unencrypted communications can be tampered with relatively easy. For instance inflight wifi puts snippet on the top of the page
- It is ensuring the info is secret and this what the web page wants you to see and not injected by someone else
- What gather from Chrome colleagues is they’re going in a direction where the lock disappears and they want people to not think about it
- People don’t expect an ISP or anyone else to track everything
- The lock should be the default and then if something is wrong or there is something malicious maybe shows warning sign
- People have certain expectations and how things should work and there is a push in general towards privacy
- Mozilla did a lot of study on people in Malaysia and it’s interesting because they don’t really care security
- People’s priorities are difficult. How to reach those people in other places that might not care?
- Never had to explain the URL or bar but would probably be way too technical. There is the domain part and it’s explaining where you want to go, and after the slash talk in terms of sub-pages
- He would not call the front bit a protocol, but would explain HTTP was a non-encrypted version and then HTTPS which is and secure
- The address or location bar for him is mostly a way to access things that he has accessed recently or search which include mostly typing just parts of things and expecting it to autocomplete. Otherwise uses search and bookmarks mainly.
- Never really type an address because really don’t remember ever
- He remove extra information on Amazon URLS (“link sanitation”) if sending to someone. Amazon appends article URL with parameters - he was looking for x and they put in IDs, and then Amazon can make the connection if another person is looking for it.
- Some people are aware fo what’s going on - some people don’t sanitise links, just leave as is because don’t know
- Would agree with longer links would be more suspicious but shortened URLs are also suspicious
- Would assume that there are ways to make URLs better (WP as an example),  but the URL was always supposed to be a very technical thing
- Last time looked at P2P was a long time ago - distributed hash table - mostly think about it like torrents
- Want things like P2P to be as transparent as possible to people
- HTTPS is a protocol, it’s in the URL, but not sure the average person should care about P2P network that was the content delivery mechanism for visiting the particular site
- P2P for most people is a layer on top of the Internet, just like Tor, and would not give you the same security as Tor but more decentralised. This is good and bad.
- Tor browser does really well because integrated in the Onion protocol which means its able to access websites that are only accessed with Tor. The average user doesn’t have to know how all the stuff works, they don’t have to know how it works
- Authenticity as issue with content hashes? More like “Integrity” as it hasn’t changed. If you give me the hash, it doesn’t mean a lot
- Distributing files and hashing them is the whole point of P2P but you probably don’t want to communicate any of this to the user. This is except when I say here’s a hash, give me the object and I find out its not the one I was looking for and the addresses don’t match. This could happen with a malicious node in the network.
- It should be self healing in the sense the browser/client would just disregard a malicious node and try to get from someone else. There are probably ways to keep things like this transparent to the user.
- It is probably best not to show users much of encryption or P2P things. Even if users know what hashes are for instance, if I would have to compare hashes never going to do it even if I knew how. Nobody will ever compare them visually.
- People should want to use this stuff but they need to be sold it properly.
- A company that wants to make P2P cool needs to think about what is the selling point to the user. People shouldn’t have to get it, it should be just good and usable. But if you need to differentiate yourself in the market and it’s complicated what you’re doing, how do you sell that?
- P2P is just content delivery, it should just work.
- How do you make it cool enough to try it? Without calling it P2P probably.
- Can contact in the future, happy to help but not officially.