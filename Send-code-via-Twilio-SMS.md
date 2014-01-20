# 1. Create a class to manage sms
First of all, add `twilio-ruby` gem to your `Gemfile`

    gem 'twilio-ruby'

Create a model to manage the sms twilio API `app/models/send_code.rb`
```ruby 
require 'twilio-ruby'

class SendCode

   def initialize
     account_sid = "your_account_sid"
     auth_token = "your_auth_code"
     @client = Twilio::REST::Client.new account_sid, auth_token
     @t_phone = "your_twilio_phone"
   end 
   
   def send_sms(options = {})
     @client.account.sms.messages.create(options.merge!({:from => @t_phone}))
     
   end

end
```
# 2. Use the class in your model
In your user model, require the `SendCode` class

```ruby
require File.join File.dirname(__FILE__), 'send_code'
class User < ActiveRecord::Base
  has_one_time_password
  
  def authenticate(email, password)
    if email.eql?(self.email) && password.eql?(self.password)
      send_auth_code
    end
  end

  def send_auth_code
    SendCode.new.send_sms(:to => self.phone, :body => "Your OTP of my awesome website is #{self.otp_code}" 
  end
end
```

### Resources

https://www.twilio.com/docs/ruby/install