## TensorFlow Integration with Notifly 🤩💖
  Setting this up is the easiest of all! We have explored the social platforms and now comes some TensorFlow!

Assuming that you know about creating discord webhooks, follow the further instructions. If you are not aware of webhooks, head on to [Discord wiki page](https://github.com/vismitap/Notifly/wiki/Working-with-Discord)✌.
 
✅ Plug and play feature for your tensorflow callbacks  

   ```
   # create your notifier using above methods
    from notifly import discord
    notifier = discord.Notifier(r'webhook') 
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

And Done! That's it! 🎉✌ We hope you enjoy using Notifly and make Bots even more fun!🤝🎉