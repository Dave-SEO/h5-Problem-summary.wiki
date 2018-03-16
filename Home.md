https://yiiouo.github.io/page/3/
Welcome to the h5-Problem-summary wiki!
https://iview.github.io/iview-admin/#/login
######https://segmentfault.com/a/1190000009544924#articleHeader30
######http://www.cnblogs.com/jack-Star/p/3880039.html
###### http://www.jianshu.com/p/eff145fb815b
######24个Web前端人员不能错过的在线检测网站汇总
######http://url.cn/5gXx7c6
#### http://autoprefixer.github.io/   前端懒得写兼容？看看这个，一步搞定
##### https://juejin.im/entry/599d4cb96fb9a024a27bf090 插件
#####https://juejin.im/entry/59b126c46fb9a02487556964 socket.io中文文档
#####IOS中position:fixed弹出框中的input出现光标错位的问题
ios11发布后，测试人员反馈回来，键盘弹起时，input光标会定位不准。

后来查了资料，原来是position：fixed，和input一起使用会出现的bug。应该来说，是fixed在移动端支持不怎么好。

解决方案是弹出表单时,给body加一个高度
var h=$(window).height(); 
$("body,html").css({"overflow":"hidden","height":h+"px"});
当然,最后别忘了点击关闭弹窗的时候, 将页面恢复默认值

$("body,html").css({"overflow":"auto","height":"auto"}); https://www.cnblogs.com/NatChen/p/7941133.html
##### https://staxmanade.com/CssToReact/ css转react
## IOS处理点空白处不自动失去焦点的问题
     objBlurFun("input");
    //如果不是当前触摸点不在input上,那么都失去焦点
    function objBlurFun(sDom,time){
        var time = time||300;
        //判断是否为苹果
        var isIPHONE = navigator.userAgent.toUpperCase().indexOf("IPHONE")!= -1;
        if(isIPHONE){
           var obj = document.querySelectorAll(sDom);
           for(var i=0;i<obj.length;i++){
               objBlur(obj[i],time);
           }
        }
    }    
    // 元素失去焦点隐藏iphone的软键盘
    function objBlur(sdom,time){
         if(sdom){
            sdom.addEventListener("focus", function(){
                    document.addEventListener("touchend", docTouchend,false);
            },false);
                
         }else{
             throw new Error("objBlur()没有找到元素");
         }
         var docTouchend = function(event){
            if(event.target!= sdom){
                setTimeout(function(){
                     sdom.blur();
                    document.removeEventListener('touchend', docTouchend,false);
                },time);
            }
         };
        
    }
http://blog.csdn.net/wuhuang1997/article/details/78050112
//移动号码校验正则
Pattern mob = Pattern.compile("(^((13[4-9])|147|(15[0|1|2|7|8|9])|178|(18[2|3|4|7|8]))\\d{8}$)|(^1705\\d{7}$)");

//联通号码校验正则
Pattern um = Pattern.compile("(^((13[0-2])|145|(15[5|6])|17[5|6]|(18[5|6]))\\d{8}$)|(^1709\\d{7}$)");

//电信号码校验正则
Pattern tel = Pattern.compile("(^(133|153|173|177|(18[0|1|9]))\\d{8}$)|(^1(349|700)\\d{7}$)");





 var attr =[{data:'2017-1-3',cont:1},{data:'2017-1-3',cont:2},{data:'2017-1-3',cont:3},{data:'2017-1-3',cont:4},{data:'2017-1-3',cont:5},{data:'2017-1-4',cont:1},{data:'2017-1-4',cont:2},{data:'2017-1-4',cont:3},{data:'2017-1-4',cont:4},{data:'2017-1-4',cont:5}];

    function test(arr) {
        const list=[]
        for (let x of arr) {

            const i=list.length-1

            if (i>=0&&list[i].data===x.data){
                list[i].cont.push(x.cont)
            } else {
                list.push({data:x.data,cont:[x.cont]})
            }
        }
        return list
    }
    console.log(test(attr))