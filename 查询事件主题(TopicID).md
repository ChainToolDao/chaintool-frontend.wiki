在以太坊中，事件是合约中的一种特殊函数，用于记录合约中的状态变化。事件中的每个参数都会被编码为一个主题（Topic），主题的数量取决于事件的参数个数。根据事件名查询主题（TopicID）是指根据给定的事件名，计算出事件中每个参数的主题（Topic）的哈希值。

## 根据事件名查询主题(TopicID)功能

### 作用：

根据事件名查询主题（TopicID）可以计算出事件中每个参数的主题（Topic）的哈希值，方便过滤事件日志、合约开发和调试合约。

### 使用方法：

在输入框中输入事件名，点击查询按钮后。在下方会输出对应的主题，并且提供复制按钮，如果输入错误，则会提示用户输入错误。

![image](https://user-images.githubusercontent.com/126214064/228167926-aaeddd85-7658-4c75-95dd-3065869c2399.png)


### 输入格式：

支持下面三种输入格式：

Transfer(address,address,uint256)

Transfer(address indexed from, address indexed to, uint256 amount)

event Transfer(address indexed from, address indexed to, uint256 amount)


## 根据TopicID查询事件名功能

### 作用：

根据TopicID可以查询出对应的事件名。

### 使用方法：

在输入框中输入TopicID，点击查询按钮后。在下方会输出对应的事件名，并且提供复制按钮，如果没有查询用户输入TopicID对应的事件名，则输出暂未查询到对应的事件签名。


![image](https://user-images.githubusercontent.com/126214064/228169177-2e84f0e1-5d1b-4863-a814-576854720167.png)

### 输入格式：

支持下面两种输入格式：

ddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef

0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef