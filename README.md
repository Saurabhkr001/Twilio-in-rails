# 📱 Twilio SMS Gateway in Rails

A minimal Ruby on Rails 8 application that demonstrates two-way SMS messaging with [Twilio](https://www.twilio.com/): sending outbound SMS from a simple web dashboard, and receiving inbound SMS via a Twilio webhook with an automatic reply.

## ✨ Features

- **SMS Dashboard** — a clean, dark-themed single-page UI to send an SMS to any phone number, with a live character counter
- **Outbound SMS** — sends messages via the Twilio REST API through a dedicated service object
- **Inbound SMS webhook** — receives incoming messages from Twilio and auto-replies using TwiML (replies "Hi there!" to "hello", otherwise echoes the message back)
- **Error handling** — Twilio API errors are caught and logged, with user-facing flash messages indicating success/failure
- **Environment-based config** — credentials managed via `dotenv-rails`, never hardcoded

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Framework | Ruby on Rails 8.1 (Ruby 3.4.1) |
| Database | SQLite |
| SMS Provider | Twilio (`twilio-ruby` gem) |
| Frontend | ERB + Bootstrap 5 |
| Asset pipeline | Propshaft |
| JS / Reactivity | Hotwire (Turbo + Stimulus), Importmap |
| Background jobs | Solid Queue, Solid Cache, Solid Cable |
| Config | dotenv-rails |
| Testing | Minitest, Capybara |
| Deployment | Docker, Kamal, Thruster |

## 🗂 How It Works

- **`TwilioSmsService`** (`app/services/twilio_sms_service.rb`) wraps the Twilio REST client. It reads `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, and `TWILIO_PHONE_NUMBER` from the environment and exposes `send_sms(to, body)`, returning `false` and logging the error if Twilio raises a `RestError`.
- **`PagesController`** renders the SMS dashboard (`index`) and handles form submission (`create`), calling `TwilioSmsService` and redirecting back with a flash notice/alert.
- **`SmsController`** handles the `receive_sms` webhook. It skips CSRF verification (required for external POSTs), logs the incoming message, builds a TwiML response based on the message body, and returns it as XML for Twilio to relay back to the sender.

## 🚀 Getting Started

### Prerequisites

- Ruby 3.4.1
- Bundler
- SQLite3
- A [Twilio account](https://www.twilio.com/try-twilio) with an SMS-capable phone number

### Installation

```bash
git clone https://github.com/Saurabhkr001/Twilio-in-rails.git
cd Twilio-in-rails
bundle install
```

### Environment Variables

Create a `.env` file in the project root:

```
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_PHONE_NUMBER=+1xxxxxxxxxx
```

> ⚠️ Never commit `.env` — make sure it's listed in `.gitignore`.

### Database Setup

```bash
rails db:create
rails db:migrate
```

### Running the App

```bash
rails server
# or
bin/dev
```

Visit `http://localhost:3000` to open the SMS dashboard.

## 📲 Usage

### Sending an SMS

1. Open the dashboard at `/`.
2. Enter a recipient phone number (with country code, e.g. `+919999999999`) and a message body.
3. Submit the form — it posts to `/send_sms`, which sends the SMS via Twilio and shows a success or error flash message.

You can also call the service directly from any controller or console:

```ruby
TwilioSmsService.new.send_sms("+919999999999", "Hello from Rails!")
```

### Receiving an SMS (Webhook)

Twilio needs a publicly reachable URL to deliver inbound messages. In development, use a tunneling tool such as [ngrok](https://ngrok.com/):

```bash
ngrok http 3000
```

Then, in the Twilio Console, set your phone number's **"A message comes in"** webhook to:

```
https://<your-ngrok-subdomain>.ngrok.io/webhooks/sms
```

When someone texts your Twilio number:
- Replying `hello` returns a greeting.
- Any other message gets echoed back with a hint to reply "hello".

## 🗺 Routes

| Method | Path | Description |
|---|---|---|
| `GET` | `/` | SMS dashboard (send form) |
| `POST` | `/send_sms` | Sends an outbound SMS via Twilio |
| `POST` | `/webhooks/sms` | Twilio webhook for inbound SMS (returns TwiML) |
| `GET` | `/up` | Rails health check |

## 🧪 Running Tests

```bash
rails test
```

## 📁 Project Structure

```
app/
  controllers/
    pages_controller.rb   # Dashboard + outbound SMS
    sms_controller.rb     # Inbound SMS webhook (TwiML response)
  services/
    twilio_sms_service.rb # Twilio REST client wrapper
  views/
    pages/index.html.erb  # SMS dashboard UI
config/
  routes.rb                # /, /send_sms, /webhooks/sms
```

## 🚢 Deployment

The app includes a `Dockerfile` and Kamal configuration (`config/deploy.yml`) for container-based deployment.

```bash
kamal setup
kamal deploy
```

Make sure your Twilio environment variables are configured as secrets on your deployment target, and update your Twilio webhook URL to point at your production domain.

## 🔐 Security Notes

- Keep `TWILIO_AUTH_TOKEN` secret — treat it like a password.
- The inbound webhook skips CSRF protection (required since Twilio is an external caller); consider validating the `X-Twilio-Signature` header in production to confirm requests genuinely come from Twilio.

## 🧭 Possible Improvements

- Validate Twilio webhook signatures for security
- Background job queue (Solid Queue is already included) for sending SMS asynchronously
- Persist sent/received messages to the database for history/auditing
- OTP-based authentication flow using the existing SMS infrastructure
