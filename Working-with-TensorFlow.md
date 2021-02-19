## TensorFlow Integration with Notifly 🤩💖
  Setting this up is the easiest of all! We have explored the social platforms and now comes some TensorFlow!

Assuming that you know about creating discord webhooks, follow the further instructions. If you are not aware of webhooks, head on to [Discord wiki page](https://github.com/rexdivakar/Notifly/wiki/Working-with-Discord)✌.
✅ This works best for GPU enabled devices. If you are working on [Google Collab](https://colab.research.google.com/), don't forget to enable GPU by going to Runtime > Change runtime type > select GPU in hardware accelerator.

✅ Use the following code for your tensorflow callbacks and replace just one thing ie: webhook link 

   ```
   # create your notifier using above methods
    from notifly import discord
    notifier = discord.Notifier(r'your webhook link')       #Replace your webhook link here.
    class MyNotifierCallback:

        @notifier.notify_on_epoch_begin(epoch_interval=1, graph_interval=1, hardware_stats_interval=1)
        def on_epoch_begin(self, epoch, logs=None):
            pass

        @notifier.notify_on_epoch_end(epoch_interval=1, graph_interval=1, hardware_stats_interval=1)
        def on_epoch_end(self, epoch, logs=None):
            pass

        @notifier.notify_on_train_begin()
        def on_train_begin(self, logs=None):
            pass
 
        @notifier.notify_on_train_end()
        def on_train_end(self, logs=None):
            pass

    model.fit(callbacks=[MyNotifierCallback()])
   ```  

✅ And Done! Go to your Discord server and you will be able to see output at the end like this:
    
![Discord Output](https://i.imgur.com/oDVM244.png)

✅ For Collab Users, the output is shown there as well
    
![Collab](https://i.imgur.com/tI85Xis.png)

That's it! 🎉✌ 

✨Not just `Discord`, we can integrate `TensorFlow` with other social media platforms like `Slack` and `Telegram` too. Just remember to import the right package and paste Auth Key for Telegram and webhook for Slack. Refer [Telegram wiki](https://github.com/rexdivakar/Notifly/wiki/Working-with-Telegram) and [Slack wiki](https://github.com/rexdivakar/Notifly/wiki/Working-with-Slack) for more instructions.

TensorFlow Integration can track the following ✨:

🎯 CPU usage on each epoch

🎯 RAM usage

🎯 GPU usage

🎯 GPU Temp

🎯 GPU Memory usage

🎯 Unused GPU memory

🎯 Training loss and accuracy

## Some Trivia about the code for the curious cats 🤔🤩:

 `def notify_on_epoch_begin(self, epoch_interval, graph_interval, hardware_stats_interval):` helps to send messages like: 

✅ graph_interval

✅ epoch_interval

✅ hardware_stats_interval

Awesome right? ✨ Keep using Notifly and make it more awesome! Oh! We are open for your contributions too! 🤩 Please refer the [CONTRIBUTING.md](https://github.com/rexdivakar/Notifly/blob/main/CONTRIBUTING.md) before raising a PR!
We hope you enjoy using Notifly and make bots even more fun!🤝🎉