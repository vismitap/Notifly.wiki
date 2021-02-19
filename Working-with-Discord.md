## Discord Integration with Notifly!✨

Good news for all Discord Lovers!💖🤩

Notifly is friends with [Discord](https://discord.com) too!🤝
The process is not that long and is pretty straight forward.

✅ Create your own server. 

✅ Create server webhook.
 
If you don't know much about webhooks, visit [Discord webhooks page](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks) to know more.

✅ Create a `sample.py` file and paste the following code.

  ```
  from notifly import discord
  x = discord.Notifier(r'webhook')       #create object of class Notifier
  x.send_message('message')      #send message
  x.send_file("file address")        #send file
  x.send_file("image address")       #send image
  ```
✅  Run the code.
Done 😄✌!! That was easy! Isn't it? Continue to the [next page](https://github.com/rexdivakar/Notifly/wiki/Working-with-Slack) for Integration with Slack!🎉
