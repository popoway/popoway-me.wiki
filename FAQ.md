## General

Q: Yet another personal website? Why? What is the motivation?  
A: Because there's no cross-platform app with good UX and maximum browser (client) compatibility. Also a dynamic service can be heavy, and static content generators are not _quite_ handy. 

Q: What is the geography of popoway.me?  
A: popoway.me is primarily made in Queens, New York, United States, with a few hotfixes in China, Canada, Russia, Switzerland, and United Kingdom. The source code is hosted in the U.S. on GitHub servers. Main server for beta and stable version is located in Newark, NJ. Content is delivered through CloudFlare, Amazon, and Incapsula CDNs. Domain names are registered in the U.S. Snapshots for master branch is available using Heroku services (US-east).

Q: Are there plans to commercialize popoway.me?  
A: popoway.me will always remain free and ad-free, at least for personal use. If you're asked to pay for “full version” or “ad removal”, most probably it's a scam. The only official app is https://popoway.me and source code can be downloaded from [GitHub releases](https://github.com/popoway/popoway-me/releases).

## Compatibility

Q: What are some supported platforms?   
A: Check the list [here](https://github.com/popoway/popoway-me/wiki/Supported-Platforms).

## Security and Privacy

Q: Does it send my data anywhere?  
A: Yes it does! However it only sends analytical information relating to your browsing experience towards _popowayCloud Analytics_ and _Google Analytics_ services in order for the better improvement of the app. Read the Privacy & Cookie Policy [here](https://blog.popoway.cloud/privacy-cookie-policy/). Use browser extensions to block them if it's a concern for you.

Q: I've found a security vulnerability.  
A: Please [contact the author](mailto:popoway@popoway.cloud). PGP key available [here](http://go.popoway.cloud/sconkb).

Q: I encountered a server error.  
A: Please contact the author using [this email address](mailto:support@popoway.cloud).

## Update

Q: How do I get this app up-to-date?  
A: No action is required as the app update itself automatically. However if it is not able to fetch updates for some reason then you’ll need to add parameter `--force-update` or `?force-update=1`, depending on your platform. 

Q: Are updates secure?  
A: Yes, updates are delivered only via HTTPS and checked for a valid signature before unpacking.

## Self-hosting

Q: Which server should I use?  
A: Any static server (nginx, apache, IIS, ...). The app consists of only a few HTML files, along with some supportive assets. Here you will find some useful tips about self-hosting.

Q: Can I make any modifications to the source code?   
A: Of course yes! popoway-me uses [MIT License](https://github.com/popoway/popoway-me/blob/master/LICENSE).

## Features

Q: When will my issue be fixed?  
A: Please check the Milestone field for this issue. Possible values:  

* vN.M.x: in the upcoming hotfix for currently published version
* vN.M: in vN.M release, according to the roadmap
* vN.x: in some release after current release
* Future: I don't know, maybe never

If an issue is assigned, this means that it's already implemented and you can test it on beta.popoway.me

Q: I want a feature.  
A: You can either open a feature request or submit a pull request with it.

Q: Will you implement it if I donate?  
A: Donation is a way to say “thank you”, it does not imply any type of service contract.