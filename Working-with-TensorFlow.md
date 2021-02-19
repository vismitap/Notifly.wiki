## TensorFlow Integration with Notifly 🤩💖
  Setting this up is the easiest of all! We have explored the social platforms and now comes some TensorFlow!

Assuming that you know about creating discord webhooks, follow the further instructions. If you are not aware of webhooks, head on to [Discord wiki page](https://github.com/vismitap/Notifly/wiki/Working-with-Discord)✌.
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

That's it! 🎉✌ We hope you enjoy using Notifly and make bots even more fun!🤝🎉