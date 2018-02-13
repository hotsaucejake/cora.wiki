# Introduction

Cora comes with a thorough middleware system, which is flexible and powerful. It allows you to hook custom integration logic into multiple parts of the chatbot lifecycle, such as receiving messages, matching message patterns and sending messages back to the user. Every available middleware comes with an interface that your middleware class can implement, so you can compose your own middleware classes, the way you need them.

# Lifecycle

This chart shows you the lifecycle of the incoming chatbot requests and each steps they go through:

![Cora Lifecycle](https://cora.corus360.com/docs/img/cora_lifecycle.png)

# Received Middleware

The `received` middleware can be used to manipulate all incoming messaging service requests. This can for example be used to pre-process the incoming data and send it to a natural language processing tool. Since the received middleware needs to be applied to all incoming requests, it needs to be defined globally.
