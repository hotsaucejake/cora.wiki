# Cora

Chatbot Server for Corus360 

## Table of Contents
* [Core Concepts](#core-concepts)
   * [Hearing Messages](#hearing-messages)
      * [Basic Commands](#basic-commands)
      * [Command Parameters](#command-parameters)
      * [Matching Regular Expressions](#matching-regular-expressions)
      * [Command Groups](#command-groups)
         * [Drivers](#drivers)
         * [Middleware](#middleware)
         * [Recipients](#recipients)
      * [Fallbacks](#fallbacks)
   * [Hearing Attachments](#hearing-attachments)
      * [Introduction](#introduction)
      * [Listen for Images](#listen-for-images)
      * [Listen for Videos](#listen-for-videos)
      * [Listen for Audio](#listen-for-audio)
      * [Listen for Files](#listen-for-files)
      * [Listen for Locations](#listen-for-locations)
      * [Supported Drivers](#supported-drivers)
   * [Sending Messages](#user-content-sending-messages)
      * [Introduction](#user-content-introduction-1)
      * [Single Message Replies](#user-content-single-message-replies)
      * [Attachments](#attachments)
         * [Images](#images)
         * [Videos](#videos)
         * [Audio](#audio)
         * [Generic Files](#generic-files)
         * [Location Information](#location-information)
      * [Type Indicators](#type-indicators)
      * [Originating Messages](#originating-messages)
      * [Sending Low-Level Requests](#sending-low-level-requests)
   * [Conversations](#conversations)
      * [Starting A Conversation](#starting-a-conversation)
         * [Starting Within A Conversation](#starting-within-a-conversation)
      * [Asking Questions](#asking-questions)
      * [Asking For Images, Videos, Audio or Location](#asking-for-images-videos-audio-or-location)
      * [Structured Question With Patterns](#structured-question-with-patterns)
      * [Originating Conversations](#originating-conversations)
      * [Skip or Stop Conversations](#skip-or-stop-conversations)
      * [Caching Conversations](#caching-conversations)
   * [Events]()
      * [Introduction]()
      * [Listening To Driver Events]()
      * [Available Events]()
* [Advanced Topics]()
   * [Natural Language Processing]()
      * [Introduction]()
      * [Dialogflow]()
   * [User Information]()
      * [Introduction]()
      * [Retrieving User Information]()
         * [Retrieve the Users First Name]()
         * [Retrieve the Users Last Name]()
         * [Retrieve the User ID]()
         * [Retrieve the Username]()
         * [Retrieve the Raw User Information]()
      * [Caching User Information]()
   * [Storing Information]()
      * [Introduction]()
      * [User Storage]()
      * [Channel Storage]()
      * [Driver Storage]()
      * [Write to Storage]()
      * [Read From Storage]()
      * [Delete Items in Storage]()
* [Extending Cora]()
   * [Middleware]()
   * [Drivers]()
* [Drivers]()
   * [Amazon Alexa]()
   * [Cisco Spark]()
   * [Facebook Messenger]()
   * [HipChat]()
   * [Microsoft Bot Framework]()
   * [Nexmo]()
   * [Slack]()
   * [Telegram]()
   * [Twilio]()
   * [Web]()
   * [WeChat]()
* [Testing]()
* [FAQs]()




## Core Concepts

### Hearing Messages

#### Basic Commands

The easiest way to listen for Cora commands is by "listening" for a specific keyword and a Closure, providing a very simple and expressive method of defining bot commands.

```php
$cora->hears('foo', function ($bot) {
    $bot->reply('Hello World');
});
// Process incoming message
$cora->listen();
```

In addition to the Closure you can also pass a class and method that will get called if the keyword matches.

```php
$cora->hears('foo', 'Some\Namespace\MyBotCommands@handleFoo');
// Process incoming message
$cora->listen();

class MyBotCommands {

    public function handleFoo($bot) {
        $bot->reply('Hello World');
    }

}
```

#### Command Parameters

Listening to basic keywords is fine, but sometimes you will need to capture parts of the information your Cora users are providing. For example, you may need to listen for a command that captures a user's name. You may do so by defining command parameters:

```php
$cora->hears('call me {name}', function ($bot, $name) {
    $bot->reply('Your name is: '.$name);
});
```

You may define as many command parameters as required by your command:

```php
$cora->hears('call me {name} the {adjective}', function ($bot, $name, $adjective) {
    //
});
```
Command parameters are always encased within `{}` braces and should consist of alphabetic characters only.

#### Matching Regular Expressions

If command parameters do not give you enough power and flexibility for Cora commands, you can also use more complex regular expressions in Cora commands. For example, you may want Cora to only listen for digits. You may do so by defining a regular expression in your command like this:

```php
$cora->hears('I want ([0-9]+)', function ($bot, $number) {
    $bot->reply('You will get: '.$number);
});
```

Just like the command parameters, each regular expression match group will be passed to the handling Closure.

#### Command Groups

Command groups allow you to share command attributes, such as middleware or channels, across a large number of commands without needing to define those attributes on each individual command. Shared attributes are specified in an array format as the first parameter to the `$cora->group` method.

##### Drivers

A common use-case for command groups is restricting the commands to a specific messaging service using the `driver` parameter in the group array:

```php
$cora->group(['driver' => SlackDriver::class], function($bot) {
    $bot->hears('keyword', function($bot) {
        // Only listens on Slack
    });
});
```

##### Middleware

You may also group your commands, to send them through custom middleware classes. These classes can either listen for different parts of the message or extend your message by sending it to a third party service. The most common use-case would be the use of a Natural Language Processor like wit.ai or api.ai.

```php
$cora->group(['middleware' => new MyCustomMiddleware()], function($bot) {
    $bot->hears('keyword', function($bot) {
        // Will be sent through the custom middleware object.
    });
});
```

##### Recipients

Command groups may also be used to restrict the commands to specific recipients, meaning they get restricted to the user sending the message to Cora.

```php
$cora->group(['recipient' => '1234567890'], function($bot) {
    $bot->hears('keyword', function($bot) {
        // Only listens when recipient '1234567890' is sending the message.
    });
});
```

##### Fallbacks

Cora allows you to create a fallback method, that gets called if none of your "hears" patterns matches. You may use this feature to give Cora users guidance on how to use her.

```php
$cora->fallback(function($bot) {
    $bot->reply('Sorry, I did not understand these commands. Here is a list of commands I understand: ...');
});
```

---

### Hearing Attachments

#### Introduction

Cora does not only allow you to listen for incoming textual messages, but also gives you the ability to listen for incoming images, videos, audio messages and locations.

#### Listen For Images

Making Cora listen to incoming images is easy. Just use the `receivesImages` method on the Cora instance. All received images will be passed to the callback as a second argument.

The images returned will be an array of `Image` objects.

```php
use BotMan\BotMan\Messages\Attachments\Image;

$bot->receivesImages(function($bot, $images) {

    foreach ($images as $image) {

        $url = $image->getUrl(); // The direct url
        $title = $image->getTitle(); // The title, if available
        $payload = $image->getPayload(); // The original payload
    }
});
```

#### Listen For Videos

Just like images, you can use the `receivesVideos` method on the Cora instance to listen for incoming video file uploads. All received videos will be passed to the callback as a second argument.

The videos returned will be an array of `Video` objects.

```php
use BotMan\BotMan\Messages\Attachments\Video;

$bot->receivesVideos(function($bot, $videos) {

    foreach ($videos as $video) {

        $url = $video->getUrl(); // The direct url
        $payload = $video->getPayload(); // The original payload
    }
});
```

#### Listen For Audio

Just like images, you can use the `receivesAudio` method on the Cora instance to listen for incoming audio file uploads. All received audio files will be passed to the callback as a second argument.

The audio files returned will be an array of `Audio` objects.

```php
use BotMan\BotMan\Messages\Attachments\Audio;

$bot->receivesAudio(function($bot, $audios) {

    foreach ($audios as $audio) {

        $url = $audio->getUrl(); // The direct url
        $payload = $audio->getPayload(); // The original payload
    }
});
```

#### Listen For Files

Just like images, you can use the `receivesFiles` method on the Cora instance to listen for incoming file uploads. All received files will be passed to the callback as a second argument.

The files returned will be an array of `File` objects.

```php
use BotMan\BotMan\Messages\Attachments\File;

$bot->receivesFiles(function($bot, $files) {

    foreach ($files as $file) {

        $url = $file->getUrl(); // The direct url
        $payload = $file->getPayload(); // The original payload
    }
});
```

#### Listen For Locations

Some messaging services also allow Cora users to send their GPS location to your bot. You can listen for these location calls using the  `receivesLocation` method on the Cora instance.

The method will pass a `Location` object to the callback method.

```php
use BotMan\BotMan\Messages\Attachments\Location;

$bot->receivesLocation(function($bot, Location $location) {
    $lat = $location->getLatitude();
    $lng = $location->getLongitude();
});
```

#### Supported Drivers

Not all drivers support receiving attachments, or because of the lack of reference API, or because it has not yet been implemented in the driver itself.

---

### Sending Messages

#### Introduction

Bots send messages to deliver information and present an interface for their functionality. Cora can send messages in several different ways, depending on the type and number of messages that will be sent.

Single message replies to incoming commands can be sent using the `$bot->reply()` function.

Multi-message replies, particularly those that present questions for the end user to respond to, are sent using the `$bot->startConversation()` function and the related conversation sub-functions.

Bots can also originate messages - that means, sending messages based on some internal logic or external stimulus - using the `$bot->say()` method.

#### Single Message Replies

Once a bot has received a message using `hears()`, you may send a response using `$bot->reply()`.

This is the simplest way to respond to an incoming command:

```
$cora->hears('keyword', function (BotMan $bot) {
    $bot->reply("Tell me more!");
});
```
Do you feel like chatting some more? You may also send multiple responses in a single method.

```
$cora->hears('keyword', function (BotMan $bot) {
    $bot->reply("Tell me more!");
    $bot->reply("And even more");
});
```

#### Attachments

A common use case would be including an attachment along with your message. Depending on the messaging services that you are using, Cora can send images, videos, audio files, generic files or even location data as attachment information.

You may do this by composing your message using the `OutgoingMessage` class. This class takes care of transforming your data for each individual messaging service.

```
use BotMan\BotMan\Messages\Attachments\Image;
use BotMan\BotMan\Messages\Outgoing\OutgoingMessage;

$cora->hears('keyword', function (BotMan $bot) {
    // Create attachment
    $attachment = new Image('http://image-url-here.jpg');

    // Build message object
    $message = OutgoingMessage::create('This is my text')
                ->withAttachment($attachment);

    // Reply message object
    $bot->reply($message);
});
```

##### Images

You may use the `Image` class to attach an image URL to your outgoing message. It takes an image URL and an optional custom payload as constructor parameters,

```
use BotMan\BotMan\Messages\Attachments\Image;
use BotMan\BotMan\Messages\Outgoing\OutgoingMessage;

// Create attachment
$attachment = new Image('http://image-url-here.jpg', [
    'custom_payload' => true,
]);

// Build message object
$message = OutgoingMessage::create('This is my text')
            ->withAttachment($attachment);

// Reply message object
$bot->reply($message);
```

##### Videos

You may use the `Video` class to attach a video URL to your outgoing message. It takes a video URL and an optional custom payload as constructor parameters.

```
use BotMan\BotMan\Messages\Attachments\Video;
use BotMan\BotMan\Messages\Outgoing\OutgoingMessage;

// Create attachment
$attachment = new Video('http://video-url-here.mp4', [
    'custom_payload' => true,
]);

// Build message object
$message = OutgoingMessage::create('This is my text')
            ->withAttachment($attachment);

// Reply message object
$bot->reply($message);
```

##### Audio

You may use the `Audio` class to attach an audio URL to your outgoing message. It takes an audio URL and an optional custom payload as constructor parameters.

```
use BotMan\BotMan\Messages\Attachments\Audio;
use BotMan\BotMan\Messages\Outgoing\OutgoingMessage;

// Create attachment
$attachment = new Audio('http://audio-url-here.mp3', [
    'custom_payload' => true,
]);

// Build message object
$message = OutgoingMessage::create('This is my text')
            ->withAttachment($attachment);

// Reply message object
$bot->reply($message);
```

##### Generic Files

You may use the `File` class to attach a generic file URL to your outgoing message. It takes a file URL and an optional custom payload as constructor parameters.

```
use BotMan\BotMan\Messages\Attachments\File;
use BotMan\BotMan\Messages\Outgoing\OutgoingMessage;

// Create attachment
$attachment = new File('http://file-url-here.pdf', [
    'custom_payload' => true,
]);

// Build message object
$message = OutgoingMessage::create('This is my text')
            ->withAttachment($attachment);

// Reply message object
$bot->reply($message);
```

##### Location Information

You may use the `Location` class to attach a GPS location information to your outgoing message. It takes the latitude, longitude and an optional custom payload as constructor parameters.

```
use BotMan\BotMan\Messages\Attachments\Location;
use BotMan\BotMan\Messages\Outgoing\OutgoingMessage;

// Create attachment
$attachment = new Location(61.766130, -6.822510, [
    'custom_payload' => true,
]);

// Build message object
$message = OutgoingMessage::create('This is my text')
            ->withAttachment($attachment);

// Reply message object
$bot->reply($message);
```

#### Type Indicators

To make your bot feel and act more human, you can make it send "typing ..." indicators.

```
$cora->hears('keyword', function (BotMan $bot) {
    $bot->typesAndWaits(2);
    $bot->reply("Tell me more!");
});
```

This will send a typing indicator and sleep for 2 seconds, before actually sending the "Tell me more!" response.

Please note, that not all messaging services support typing indicators. If it is not supported, it will simply do nothing and just reply the message.

#### Originating Messages

BotMan also allows you to send messages to your chat users programatically. You could, for example, send out a daily message to your users that get's triggered by your cronjob.

The easiest way is to just specify the driver-specific recipient ID when calling the `say` method and the driver to use.

```
$cora->say('Message', 'my-recipient-user-id', TelegramDriver::class);
```

Just as the regular `reply` method, this method also accepts either simple strings or `OutgoingMessage` objects.

#### Sending Low-Level Requests

Sometimes you develop your chatbot and come to the conclusion that you would need to call a particular native messaging service API. As Cora tries to decouple as many APIs as possible, it is not possible to have all API methods for each messaging service in the core of Cora.

For this exact reason, there is the `sendRequest` method on the Cora instance. What it does is, that it calls the messaging service endpoint with the given arguments and returns a `Response` object.

```
// Calling the sendSticker API for Telegram
$cora->hears('sticker', function($bot) {
	$bot->sendRequest('sendSticker', [
		'sticker' => '1234'
	])
});
```

If your API endpoint needs a Chat-ID, User-ID or Channel-ID that Cora already knows, it will be passed along in the appropriate format for you, so you do not need to worry about it.

---

### Conversations

When it comes to chat bots, you probably don't want to simply react to single keywords, but instead, you might need to gather information from the user, using a conversation. Let's say, that you want your chat bot to provide an elegant user onboarding experience for your application users. In the onboarding process we are going to ask the user for their firstname and email address - that's a perfect fit for conversations!

#### Starting A Conversation

You can start a conversation with your users using the `startConversation` method inside a keyword callback:

```
$cora->hears('Hello', function($bot) {
    $bot->startConversation(new OnboardingConversation);
});
// Listen
$cora->listen();
```

Let's take a look at the `OnboardingConversation` class:

```
class OnboardingConversation extends Conversation
{
    protected $firstname;

    protected $email;

    public function askFirstname()
    {
        $this->ask('Hello! What is your firstname?', function(Answer $answer) {
            // Save result
            $this->firstname = $answer->getText();

            $this->say('Nice to meet you '.$this->firstname);
            $this->askEmail();
        });
    }

    public function askEmail()
    {
        $this->ask('One more thing - what is your email?', function(Answer $answer) {
            // Save result
            $this->email = $answer->getText();

            $this->say('Great - that is all we need, '.$this->firstname);
        });
    }

    public function run()
    {
        // This will be called immediately
        $this->askFirstname();
    }
}
```

All conversations that your bot might use need to extend the abstract Conversation class and implement a `run` method.

This is the starting point of your conversation and get's executed immediately.

As you can see in the onboarding conversation, we have two questions that get asked one after another. Just like a regular conversation, the bot first asks for the firstname and saves the value in the conversation object itself. Beware that your class variables must be declared as `protected` or `public` so that they can be saved in cache.

After it retrieves an answer from the user, the callback gets executed and the bot asks the next question, which retrieves the user's email address.

##### Starting Within a Conversation

When you build more and more conversations, you probably also want to connect them. This is when it gets very useful to start a conversation within another one.

```
public function askEmail()
{
	$this->ask('One more thing - what is your email?', function(Answer $answer) {
		// Save result
		$this->email = $answer->getText();

		$this->say('Great - that is all we need, '.$this->firstname);

		$this->bot->startConversation(new FavouriteLunchConversation());
	});
}
```

#### Asking Questions

Cora gives you two ways to ask your users questions. The straight forward aproach is simply using a string as a question:

```
// ...inside the conversation object...
public function askMood()
{
    $this->ask('How are you?', function (Answer $response) {
        $this->say('Cool - you said ' . $response->getText());
    });
}
```

Instead of passing a string to the `ask()` method, it is also possible to create a question object. The question objects make use of the interactive messages from supported messaging services to present the user buttons to interact with. 

When passing question objects to the `ask()` method, the returned `Answer` object has a method called `isInteractiveMessageReply` to detect, if the user interacted with the message and clicked on a button or simply entered text. 

Creating a simple Question object:

```
// ...inside the conversation object...
public function askForDatabase()
{
    $question = Question::create('Do you need a database?')
        ->fallback('Unable to create a new database')
        ->callbackId('create_database')
        ->addButtons([
            Button::create('Of course')->value('yes'),
            Button::create('Hell no!')->value('no'),
        ]);

    $this->ask($question, function (Answer $answer) {
        // Detect if button was clicked:
        if ($answer->isInteractiveMessageReply()) {
            $selectedValue = $answer->getValue(); // will be either 'yes' or 'no'
            $selectedText = $answer->getText(); // will be either 'Of course' or 'Hell no!'
        }
    });
}
```

#### Asking For Images, Videos, Audio or Location

With Cora, you can easily let your bot receive images, videos, audio files or locations. The same approach can be applied to your conversation. This is especially useful if you only want Cora users to provide you with specific attachment types.

You might use the `askForImages` method to ask your bot users a question and only accept one or more images as a valid answer:

```
// ...inside the conversation object...
public function askPhoto()
{
    $this->askForImages('Please upload an image.', function ($images) {
        // $images contains an array with all images.
    });
}
```

The callback will receive an array containing all images the user has sent to the bot. By default, if the user does not provide a valid image, the question will just be repeated. But you can alter it, by specifying a third parameter. This is the callback that will be executed, once the provided message is not a valid image.

```
// ...inside the conversation object...
public function askPhoto()
{
    $this->askForImages('Please upload an image.', function ($images) {
        //
    }, function(Answer $answer) {
        // This method is called when no valid image was provided.
    });
}
```

Similar to the `askForImages` method, you might also ask for videos, audio files or even your chatbot user's locations.

```
// ...inside the conversation object...
public function askVideos()
{
    $this->askForVideos('Please upload a video.', function ($videos) {
        // $videos is an array containing all uploaded videos.
    });
}

public function askAudio()
{
    $this->askForAudio('Please upload an audio file.', function ($audio) {
        // $audio is an array containing all uploaded audio files.
    });
}

public function askLocation()
{
    $this->askForLocation('Please tell me your location.', function (Location $location) {
        // $location is a Location object with the latitude / longitude.
    });
}
```

#### Structured Question With Patterns

You might also want to ask your user questions, where you already know the answer should be in a fixed set of possible options. For example a simple yes or no question.

Instead of passing a closure to the `ask` method, you can simply pass it an array. BotMan will then look first for a matching pattern, and execute only the callback whose pattern is matched.

This allows the bot to present multiple choice options, or to proceed only when a valid response has been received. The patterns can have the same placeholders as the `$bot->reply()` method has. All matching parameters will be passed to the callback function.

```
// ...inside the conversation object...
public function askNextStep()
{
    $this->ask('Shall we proceed? Say YES or NO', [
        [
            'pattern' => 'yes|yep',
            'callback' => function () {
                $this->say('Okay - we\'ll keep going');
            }
        ],
        [
            'pattern' => 'nah|no|nope',
            'callback' => function () {
                $this->say('PANIC!! Stop the engines NOW!');
            }
        ]
    ]);
}
```

#### Originating Conversations

Just like it is possible with Cora to originate messages, it is also possible to start complete conversations on the bot's behalf. You might, for example, start a new conversation that gets triggered through your cronjob.

To do so, just use the `startConversation` method, as you would normally do, but pass a user ID and the driver name as additional arguments:

```
$cora->startConversation(new PizzaConversation(), 'my-recipient-user-id', TelegramDriver::class);
```

#### Skip or Stop Conversations

While being in a conversation it is sometimes useful to stop it for a certain reason. In order to make this possible there a two methods available in every conversation class: `skipsConversation()` and `stopsConversation()`. Inside those methods you can return true or false to skip or stop a conversation. Skip will stop the conversation just for this one request. Afterwards it will go on as if nothing happened. The stop method will delete the conversation, so there is no turning back.

The example below will stop the conversation if the message says `stop` and skip it if it says `pause`.

```
class OnboardingConversation extends Conversation
{
    protected $firstname;

    protected $email;

  public function stopsConversation(IncomingMessage $message)
	{
		if ($message->getText() == 'stop') {
			return true;
		}

		return false;
	}


	public function skipsConversation(IncomingMessage $message)
	{
		if ($message->getText() == 'pause') {
			return true;
		}

		return false;
	}

    // ...

}
```

There are several scenarios where this could be handy. For example in Facebook there is a menu in the chat. When the user clicks a menu button you want to leave a current conversation in order to show the new information. But it also possible to use this functionality on a "global" level.

```
$cora->hears('stop', function(BotMan $bot) {
	$bot->reply('stopped');
})->stopsConversation();
```

Here we are stopping the conversation through a `hears` method, where we are listening for the message `stop`. This comes handy when we want to stop a conversation, not matter which one it is. This also works for skipping.

```
$cora->hears('pause', function(BotMan $bot) {
	$bot->reply('stopped');
})->skipsConversation();
```

#### Caching Conversations

Conversations get persisted in the cache. This means that the conversation class will be serialized in order to maintain the conversation state. Keep that in mind when developing for Cora. The default cache duration is set to 30 minutes. If you need to increase or decrease this value, you can set a `conversation_cache_time` key on your Cora configuration.

```
'cora' => [
	'conversation_cache_time' => 30
],
```

---

### Events

---

## Advanced Topics

### Natural Language

---

### Processing

---

### User Information

---

### Storing Information

---

## Extending Cora

### Middleware

#### Introduction

Cora comes with a thorough middleware system, which is flexible and powerful. It allows you to hook custom integration logic into multiple parts of the chatbot lifecycle, such as receiving messages, matching message patterns and sending messages back to the user. Every available middleware comes with an interface that your middleware class can implement, so you can compose your own middleware classes, the way you need them.

#### Lifecycle

This chart shows you the lifecycle of the incoming chatbot requests and each steps they go through:

![Cora Lifecycle](https://cora.corus360.com/docs/img/cora_lifecycle.png)

#### Received Middleware

The `received` middleware can be used to manipulate all incoming messaging service requests. This can for example be used to pre-process the incoming data and send it to a natural language processing tool. Since the received middleware needs to be applied to all incoming requests, it needs to be defined globally.

##### 

### Drivers

---

## Drivers

### Amazon Alexa

---

### Cisco Spark

--- 

### Facebook Messenger

---

### HipChat

---

### Microsoft Bot Framework

---

### Nexmo

---

### Slack

---

### Telegram

---

### Twilio

---

### Web

---

### WeChat

---

## Testing

---

## FAQs
