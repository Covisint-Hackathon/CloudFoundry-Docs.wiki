###Get the CF CLI

The first step would be to download and install the CF CLI (Cloud Foundry Command Line interface). 
Download Location: https://github.com/cloudfoundry/cli#downloads

You can use the installer if you are not comfortable with downloading the binary and putting the binary on the execution path of your local machine.

Make sure the following command gives you all CF CLI options when you execute it from your command prompt.

```
>> cf
```
*>> is not part of the command. Its just to denote the prompt.*

###Make your CF CLI work with Covsint PaaS

Now lets get your standalone CF CLI connected to the Covisint Installation. To do this you need to first target the Covisint installation using your CF CLI and then login to the Covisint PaaS. 

Point to Covisint PaaS:
```
>> cf api $COVS_PaaS_URL
Setting api endpoint to $COVS_PaaS_URL...
OK


API endpoint:   $COVS_PaaS_URL (API version: 2.22.0)
Not logged in. Use 'cf login' to log in.
```

Now login with the credentials provided to you. Get in touch with Bob Doj for credentials if you need one. For this snippet I am going to use `Owais-buildit` user.

The next step is to login to the pass

```
>> cf login
API endpoint: $COVS_PaaS_URL

Email> owais-buildit

Password>
Authenticating...
OK

Targeted org BuildIt

Targeted space getstarted


API endpoint:   $COVS_PaaS_URL (API version: 2.22.0)
User:           owais-buildit
Org:            BuildIt
Space:          getstarted
>>
```

So now I am logged in and all set to push\deploy apps to the Covisint PaaS. You can see that after login I am restricted to "BuildIt" Org and "getstarted" space. Once you get your credentials you will also be restricted to a similar org and space with a predefined quota which will allow you only limited amount of memory usage.
