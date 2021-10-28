# Legal Issues

### Is your software violating any licensing agreements?  
We _shouldn't_ be.  The only third-party software we intend to use is Firebase as our database host (for now...) and their license agreement (available [here](https://firebase.google.com/terms/data-processing-terms#1.-introduction)) shouldn't pose any issues for us.  We acknowledge that data **hosted** on firebase is subject to international law, but thankfully we won't be hosting much - only passphrases, usernames, and IDs, so we shouldn't have any issues there.  It's all string fields.  
  
### Are there any intellectual property constraints placed by your client?  
Shouldn't be.  We aren't using any exterior information except for any **libraries** we end up using, which typically don't have any constraints - I'll log them here as they pile up.  
  
### Can your users use your app to break the law? post copyright works on your web app? steal information? etc.  
**Yes.**  This is the real meat and bones of this section, I imagine.  Steal information, no - info is stored on local devices, and nothing personal should be inherent to the software (if you choose to put personal info into your bio, that's your responsibility) - but if we commit to a no-moderation system, we implicitly commit to allowing copyrighted material to make its way onto our app.  Luckily, this has a lot of legal precedents.  
  
[_Sony Corp. of America v. Universal City Studios, Inc._](https://en.wikipedia.org/wiki/Sony_Corp._of_America_v._Universal_City_Studios,_Inc.) (1984)  
This case set precedent about the existence of copyrighted material on openly available platforms and has been used as a legal touchstone for decades.  In the majority opinion:  
> The question is thus whether the Betamax is capable of commercially significant non-infringing uses ... one potential use of the Betamax plainly satisfies this standard, however, it is understood: private, noncommercial time-shifting in the home. It does so both (A) because respondents have no right to prevent other copyright holders from authorizing it for their programs, and (B) because the District Court's factual findings reveal that even the unauthorized home time-shifting of respondents' programs is legitimate fair use…  
  
This has set a precedent that's been cited in many high-profile cases, namely Napster ([A&M Records, Inc. v. Napster, Inc.](https://en.wikipedia.org/wiki/A%26M_Records,_Inc._v._Napster,_Inc.)) and Grokster ([MGM Studios, Inc. V. Grokster, Ltd.](https://en.wikipedia.org/wiki/MGM_Studios,_Inc._v._Grokster,_Ltd.)).  It should be noted - in both these cases, the defendant (Napster and Grokster, respectively) were shut down.  However, they were strictly file-sharing websites with the **only use case** being the distribution of files online.  We intend to only distribute social posts and videos; any media sharing is unintended and unwelcome.  
  
In the Napster case, it was cited that:  
> We agree that if a computer system operator learns of specific infringing material available on his system and fails to purge such material from the system, the operator knows of and contributes to direct infringement. ... Conversely, absent any specific information which identifies infringing activity, a computer system operator cannot be liable for contributory infringement merely because the structure of the system allows for the exchange of copyrighted material... Napster has actual knowledge that specific infringing material is available using its system, that it could block access to the system by suppliers of the infringing material, and that it failed to remove the material.  
  
This would not be the case for us in any way.  We would not be made aware of copyrighted material on our platform, and if we were, we would have very little recourse - it's not our responsibility, as we cede all content moderation. Networks are private settings, effectively as accessible as an email, only going to chosen recipients.  They are not mass-distribution machines.  
  
In the case of Grokster, it was cited that:  
> in the absence of other evidence of [intent to promote copyright infringement], a court would be unable to find contributory infringement liability merely based on a failure to take affirmative steps to prevent infringement, if the device otherwise was capable of substantial non-infringing uses. 
  
This, again, applies to our network, as we are capable of substantial non-infringing uses - we are a social media.  
  
Legal precedent is always a rocky setting.  In 2005, the CEO of LimeWire, a similar website, was quoted:  
  
> Some people are saying that as long as I don't actively induce infringement, I'm O.K. I don't think it will work out that way ... [the Court] has handed a tool to judges that they can declare inducement whenever they want to.  
  
This may be true, and this app may face legal trouble despite the precedent we've listed.  However, based on every preceding court case, the Mesosphere application does not encourage copyright infringement, has substantial non-infringing uses, and cannot moderate its content.  Other websites (BitTorrent, Pirate Bay) operate under a similar model and have had enduring success.  This, uncertain as it may be, is likely the best we can hope for.  
  
Should legal precedent face changes over the next few years, alternatives could be enacted.  Posts could be reportable and then, after manual review, users could be removed from the network, their posts removed, if they were found to be sharing copyrighted material.  This would require staff and support, but it is _possible_.  Under current legal precedent, however, it is unnecessary.
