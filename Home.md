# Welcome to the OpenAI Chat Bot PWA with TypeScript research!

## Why am I working on this project?
For more school education I choose as specialization the "Smart mobile" route. In this semester we need create one individual project per 4 weeks so one Android, one IOS and one PWA / hybrid app. To determine the project case when spun a wheel with numbers on it and the number was a project we needed to make.

After I spun the wheel to determine a project I got the maps and navigations case. But as the teacher thought this was to easy for me I needed to spin the wheel again to make a combined project of two tech cases. I am firstly going to start making the maps and navigation and after that I will make another repository for the second project (AI chat bot). Finally I will combine these two projects to make one where I combine the two tech cases. The current repository is for the chat bot case.

## What is the project I will be working on in this repo?
In this repository I will be working on the first tech case I got: "AI Chat Bot". The app will have the following requirements:
* Needs to be a PWA
* Smart phone design
* Desktop design
* Use OpenAI API
* Handle any errors

## Where do I start?
One of the newest, freshest things at this time is ofcource ChatGPT by openAI. I will be using their API to intergrated into a Next.js project that I already setup a PWA template for. I will search on Youtube for a video that explains how to use the API.

# Research

## What is ChatGPT?
ChatGPT is an AI chat bot that was made by OpenAI. It was released for public use on 30 November 2022. You can ask ChatGPT almost anything within reason. It will give an answer in a human like as it was trained on human data. You can ask it questions by typing it the chat box and it remembers the conversation so you can ask follow up questions.

### Source(s):
* https://www.pcguide.com/apps/what-is-chat-gpt/
* https://openai.com/blog/chatgpt

## How to use the OpenAI API in a Next.js project
First of all we need to install the npm packages we are going to use.

```cmd
npm i openai react-usestateref
```
The next package is optional because you can make your own design with custom CSS

```cmd
npm i -D tailwindcss postcss autoprefixer
```

If you installed this optional package you will need to initialize it with the command

```cmd
npx tailwind init -p
```

Navigate to tailwind.config.js and write the following code in it.

```js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
      "./pages/**/*.{js,ts,jsx,tsx}",
      "./components/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

Then open the global.css inside the styles folder and replace all the css with

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

Now we need to create an environment (.env) file inside of the root directory and write the following key inside of it.

```env
OPENAI_API_KEY=
```
And fill in the key with an actual API key from the [openAI website](https://platform.openai.com/account/api-keys)

Now create a new file under the `pages -> api` folder called `generate-answer.ts`

In this file we firstly need to make some imports:

```ts
import type {NextApiRequest, NextApiResponse} from "next";
import {Configuration, OpenAIApi} from "openai";
```

Then make a type called `ResponseData`:

```ts
type ResponseData = {
	text: string;
}
```

And an interface for the call:

```ts
interface GenerateNextApiRequest extends NextApiRequest {
	body: {
		prompt: string;
	}
}
```

Then we need to make a connection to the openAI package using the key of the `.env` file.

```ts
const configuration = new Configuration({
	apiKey: process.env.OPENAI_API_KEY
});

const openapi = new OpenAIApi(configuration);
```

And now we need to create a handler for making the call and handling it using the type and interface we made earlyer.

```ts
export default async function handler(
	req: GenerateNextApiRequest,
	res: NextApiResponse<ResponseData>
) {
	const prompt = req.body.prompt;

	if (!prompt || prompt === '') {
		return new Response("Please send your prompt", {status: 400});
	}

	const aiResult = await openapi.createCompletion({
		model: "text-davinci-003",
		prompt: `${prompt}`,
		temperature: 0.9,
		max_tokens: 2048,
		frequency_penalty: 0.5,
		presence_penalty: 0
	})

	const response = aiResult.data.choices[0].text?.trim() || "Sorry there was a problem!";
	res.status(200).json({text: response})
}
```

The next thing to do is make the UI of the application in the `index.tsx` file. First we make the imports that we are going to need.

```tsx
'use client';
import useState from "react-usestateref";
```
Then we need an enum to know if the text belongs to the user or the bot.

```tsx
enum Creator {
    Me = 0,
    Bot = 1
}
```

Then we need a interface for the message.

```tsx
interface MessageProps {
    text: string,
    from: Creator,
    key: number
}
```

And one for the input.

```tsx
interface InputProps {
    onSend: (input: string) => void;
    disabled: boolean
}
```

Now we need to make a component for the chat message.

```tsx
const ChatMessage = ({text, from}: MessageProps) => {
    return (
        <>
            {from == Creator.Me && (
                <div className="bg-white p-4 rounded-lg flex gap-4 items-center whitespace-pre-wrap">
                    <p className="text-gray-700">{text}</p>
                </div>
            )}
            {from == Creator.Bot && (
                <div className="bg-gray-100 p-4 rounded-lg flex gap-4 items-center whitespace-pre-wrap">
                    <p className="text-gray-700">{text}</p>
                </div>
            )}
        </>
    )
}
```

And one for the input.

```tsx
const ChatInput = ({onSend, disabled}: InputProps) => {
    const [input, setInput] = useState("");

    const sendInput = () => {
        onSend(input);
        setInput("")
    }

    const handleKeyDown = (event: any) => {
        if (event.keyCode === 13) {
            sendInput()
        }
    }

    return (
        <div className="bg-white border-2 p-2 rounded-lg flex justify-center">
            <input
                value={input}
                onChange={(ev: any) => setInput(ev.target.value)}
                className="w-full py-2 px-3 text-gray-800 rounded-lg focus:outline-none"
                type={"text"}
                placeholder={"Ask me anything"}
                disabled={disabled}
                onKeyDown={(ev) => handleKeyDown(ev)}
            />
        </div>
    )
}
```

Lastly we will make the call in the home page and show the components looping through the answers.

```tsx
export default function Home() {
    const [messages, setMessages, messagesRef] = useState<MessageProps[]>([]);
    const [loading, setLoading] = useState(false);

    const callApi = async (input: string) => {
        setLoading(true);

        const myMessage: MessageProps = {
            text: input,
            from: Creator.Me,
            key: new Date().getTime()
        }

        setMessages([...messagesRef.current, myMessage]);

        const response = await fetch("/api/generate-answer", {
            method: "POST",
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify({
                prompt: input
            })
        }).then((response) => response.json())
        setLoading(false)

        if (response.text)  {
            const botMessage: MessageProps = {
                text: response.text,
                from: Creator.Bot,
                key: new Date().getTime()
            };
            setMessages([...messagesRef.current, botMessage])
        } else {

        }
    }

    return (
        <main className="relative max-w-2xl mx-auto">
            <div className="sticky top-0 w-full pt-10 px-4">
                <ChatInput onSend={(input) => callApi(input)} disabled={loading} />
            </div>

            <div className="mt-10 px-4">
                {messages.map((msg: MessageProps) => (
                    <ChatMessage text={msg.text} from={msg.from} key={msg.key} />
                ))}
                {messages.length == 0 && <p className="text-center text-gray-400">At your service!</p> }
            </div>
        </main>
    )
}

```

With this all you will have a working chatbot using the OpenAI API package.

### Source(s):
* https://www.youtube.com/watch?v=I14_HrJktIs

## Result
As result you will have a working chatbot looking something like this,

![image](https://user-images.githubusercontent.com/43666923/228231006-5fd67881-c20a-476d-a2eb-70907f4f4760.png)



## Conclusion


## Advice
