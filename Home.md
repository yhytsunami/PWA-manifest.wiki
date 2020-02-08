Welcome to the PWA-manifest wiki!
Pwa基础
1.	体会
Pwa是一套让web应用在移动端能进行更好的体会的项目模式，能够让用户在使用的时候有使用原生应用的类似体验，但是又不需要进行重复开发，只需要进行pwa模式增强改造就行了。
Pwa基本构成：
	1https服务器
	2manifest
	3service worker
2.	Pwa基础
2.1.	Manifest
Manifest配置是web应用模仿pwa的基础，配置好了manifest web应用就有了像原生应用程序类似的体验。
2.2.	Web worker和servcie worker
2.2.1.	Web worker
加载，使用单独的js进行加载，与加载的页面进行通信，webworker和页面的当前线程是独立的webworker并没有改变js单线程的本质，webworker多线程指的是浏览器多线程，因为浏览器可以提供多个js引擎的实例，每个实例可以独立的运行相应的程序，但在每个js引擎实例中js脚本还是在单线程得执行，每个实例就相当于一个webworker。，webWorker.onmessage=function(event){event.data};
webWorker中，postMessage是返回数据的方法。
2.2.2.	Service worker
 前端页面的xxx worker基本都是类似web worker的js的独立实例。
内置对象中有serviceWorker，但是需要注册js文件
2.3.	Service worker的基本使用和常用api
2.3.1.	Web页面中的注册
前端页面的worker技术是基于独立的js实例对象占用独立线程，所以service worker需要独立的js文件。
前端内置的对象navigator中有serviceWorker对象，但是需要将serviceWorker的js进行注册。
 
2.3.2.	Service worker的基本事件和生命周期和作用域
基本事件
install，注册或js修改重新自动注都会触发，
activate，
js改变后会重新install，但是在等待激活状态，可以在install事件中跳过等待直接激活，promise对象的eventuntil避免并发问题。
 
激活后sw要获得所有打开标签页的控制权。
	 
Fetch,api，serviceWorker中用于请求资源。
fetch(url,cb)
	
	cache,对请求的资源进行缓存，key就是请求资源的url，value就是访问资源的值
2.4.	Notification
用于浏览器弹出提示，需要允许的时候才可以使用。
 
只有在允许的时候才能弹出通知，
在默认的情况下，可以使用Notification.requestPermission();用js主动向用户申请权限，让用户自行判断是否弹出通知的权限。
 
弹窗的方式，new Notification("提示",{body:"弹出提示"});
 

navigator判断是否离线的状态
 

Window的online和offline事件监听重新连接网络和从网络连接中断开的事件。
 
 
2.5.	notification
