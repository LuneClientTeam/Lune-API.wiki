用到的文件：
Lune客户端SDK: https://www.lanzoux.com/iJSV2h7zgbg

![](https://qian-xia233.coding.net/api/project/7926988/files/21924736/imagePreview)
将 Lune客户端SDK 导入
![](https://qian-xia233.coding.net/api/project/7926988/files/21924737/imagePreview)

创建一个类在lune包下
![](https://qian-xia233.coding.net/api/project/7926988/files/21924738/imagePreview)
!!!包名与类名不可更改!!!

该类需要继承me.superskidder.lune.openapi.LunePlugin类

# 创建Module
我们随便创建一个类
该类需要继承me.superskidder.lune.Modules.Mod类
构造方法：

`    public Spammer(){`
        `super("Spammer", ModCategory.Player);`
    `}`

触发器
`    @EventTarget`
    `public void onUpdate(EventUpdate event){`
        `if (timer.delay(delay.getValue())) {`
            `mc.thePlayer.sendChatMessage("我爱SuperSkidder");`
            `timer.reset();`
        `}`
    `}`

`/**`
 `* @Description: 刷屏器`
 `* @Author: MarShall`
 `* @Create: 2020/10/6 18:11`
 `**/`
`public class Spammer extends Mod {`
    `// Lune自带的一个计时器 也可以使用自己的`
    `private TimerUtil timer = new TimerUtil();`
    `public String message = "我爱SuperSkidder";`

    `// 参数： 名字， 默认值， 最小值， 最大值`
    `private Num<Double> delay = new Num<>("Delay", 1000.0, 500.0, 10000.0);`

    `public Spammer(){`
        `super("Spammer", ModCategory.Player);`
        `this.addValues(delay);`
    `}`

    `@EventTarget`
    `public void onUpdate(EventUpdate event){`
        `if (timer.delay(delay.getValue())) {`
            `mc.thePlayer.sendChatMessage(message);`
            `timer.reset();`
        `}`
    `}`
`}`

## 注册命令
`/**`
 `* @Description: 修改刷屏器的内容`
 `* @Author: MarShall`
 `* @Create: 2020/10/6 18:16`
 `**/`
`public class CommandSpammer extends Command {`
    `public CommandSpammer(){`
        `super("Spammer", "spam", "spa");`
    `}`

    `/**`
     `* 用户调用该命令将执行该方法`
     `* @param strings 用户传入的参数`
     `*/`
    `@Override`
    `public void run(String[] strings) {`
        `if(strings.length < 1){`
            `PlayerUtil.sendMessage(".spammer <刷屏内容>");`
            `return;`
        `}`

        `StringBuilder sb = new StringBuilder();`
        `for (String s : strings) {`
            `sb.append(s).append(" ");`
        `}`
        `Spammer spam = (Spammer) ModuleManager.getModByClass(Spammer.class);`
        `spam.message = sb.toString();`
        `PlayerUtil.sendMessage("刷屏内容已设置为" + spam.message);`
    `}`
`}`

之后，我们应该在PluginMain里面注册这些功能和命令

`/**`
 `* @Description: 插件入口`
 `* @Author: MarShall`
 `* @Create: 2020/10/6 18:07`
 `**/`
`public class PluginMain extends LunePlugin {`
    `public PluginMain() {`
        `super("Spammer", "MarShall", 1.0F);`
    `}`

    `/**`
     `* 该方法将会在所有命令注册完毕后调用`
     `* @param commandManager`
     `*/`
    `@Override`
    `public void onCommandManagerLoad(CommandManager commandManager) {`
        `commandManager.addCMD(new CommandSpammer());`
    `}`

    `/**`
     `* 该方法将会在所有功能注册完毕后调用`
     `* @param moduleManager`
     `*/`
    `@Override`
    `public void onModuleManagerLoad(ModuleManager moduleManager) {`
        `moduleManager.addModule(new Spammer());`
    `}`

    `/**`
     `* 该方法将会在客户端加载前调用（标题被修改为 “Lune + 版本号” 前）`
     `* @param lune`
     `*/`
    `@Override`
    `public void onClientStart(Lune lune) {`
        `System.out.println(this.pluginName + "已加载！");`
    `}`

    `/**`
     `* 该方法将会在客户端关闭前调用`
     `* @param lune`
     `*/`
    `@Override`
    `public void onClientStop(Lune lune) {`
        `System.out.println(this.pluginName + "已卸载！");`
    `}`
`}`
代码完成后 我们将该插件导出
![](https://qian-xia233.coding.net/api/project/7926988/files/21924766/imagePreview)
![](https://qian-xia233.coding.net/api/project/7926988/files/21924769/imagePreview)

# 插件的使用
导出后我们使用启动器运行Lune客户端（非SDK）
找到Lune客户端的配置文件夹内的Plugins文件夹
将编译出的jar文件放进去

进入到单机游戏或服务器中输入
`.plugins reload` 重载插件
`.plugins list` 查看加载的所有插件

之后就会在选择的分类中看到自己的Module了