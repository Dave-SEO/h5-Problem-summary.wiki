            $('#wd').bind('focus',filter_time);  // 监听获取焦点事件，回调一个setinterval函数
             filter_time = function(){  
                var time = setInterval(filter_staff_from_exist, 100);  
                $(this).bind('blur',function(){  // 失去焦点停止setInterva函数
                 clearInterval(time);  
               });  
             }; 
              filter_staff_from_exist = function(){  
              }  
            