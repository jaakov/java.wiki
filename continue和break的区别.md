####1.continue用法
     public void testContinue1() { 
        System.out.println("--------测试continue-------"); 
        for (int i = 1; i <= 5; i++) { 
            if (i == 3) continue; 
            System.out.println("i=" + i); 
        } 
运行结果：    
i=1    
i=2     
i=4     
i=5     

>continue用于结束本次循环。

####2.break用法
     public void testBreak1() { 
        System.out.println("--------测试break1-------"); 
        for (int i = 1; i <= 5; i++) { 
            if (i == 3) break; 
            System.out.println("i=" + i); 
        }     
运行结果：   
i=1     
i=2    
>break用于结束整个循环。