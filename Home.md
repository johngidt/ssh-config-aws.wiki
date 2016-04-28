Welcome to the ssh-config-aws wiki!

Some notes to get this working.

# NameError: uninitialized constant AWS

http://ruby.awsblog.com/blog?number=2&size=10

## Upcoming Stable Release of AWS SDK for Ruby - Version 2

January 28, 2015 Trevor Rowe 

We plan to release version 2 of the AWS SDK for Ruby next week. We will remove the preview flag from the 2.0 version of aws-sdk.

Specify Your Version Dependencies

The AWS SDK for Ruby uses semantic versioning. Updates within version 1 are backwards compatible.

Version 2 of the aws-sdk gem is not backwards compatible.

If you depend on the aws-sdk gem today, and do not specify the major version, please add this now. If not, you may run into issues when you bundle update.
	
    # Gemfile
    gem 'aws-sdk', '< 2.0'
    
    # gemspec
    spec.add_dependency('aws-sdk', '< 2.0')
    NameError: uninitialized constant AWS

If you receive this error, you likely have a dependency on aws-sdk and have updated so that you now have version 2 installed. Version 2 uses a different module name, so it does not define AWS.


The aws-sdk gem is empty, and simply requires version 1 or version 2 specific gems. This allows you to install version 1 and version 2 in the same application.
Option A, for existing users
	
    # Gemfile
    gem 'aws-sdk', '~> 1'
    gem 'aws-sdk-resources', '~> 2'
    
    # in code
    require 'aws-sdk'
    require 'aws-sdk-resources'
    Option B, for new users
	
    # Gemfile
    gem 'aws-sdk-v1'
    gem 'aws-sdk', '~> 2'
    
    # in code
    require 'aws-sdk-v1'
    require 'aws-sdk'

# zlib is missing; necessary for building libxml2

https://github.com/sparklemotion/nokogiri/issues/1188

    apt-get install libghc-zlib-dev