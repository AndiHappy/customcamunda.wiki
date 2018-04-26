Camunda的组成是：      

![Camunda的组成](https://docs.camunda.org/manual/7.8/introduction/img/architecture-overview.png)     

我们主要关注的是Engine，其中的三个简写：BPMN，CMMN，DMN。            
其中BPMN，真的是流程定义规范，国际通用的，最新的是bpmn2.0规范。       
CMMN：Case Management       
DMN：Business Decision Management       

其中的CMMN和DMN都是一种标识商业行为的一种规范，只不过不想BPMN那样常用。        

我们主要关心的还是Engine的行为规范。     

![engine的行为规范](https://docs.camunda.org/manual/7.8/user-guide/process-engine/img/api.services.png)     

具体的每一个服务负责的内容，可以在源码里面慢慢的说明。我们需要搭建的engine提供的另外的一项功能：REST接入和服务的能力。     

