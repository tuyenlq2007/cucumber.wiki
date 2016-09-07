#english-guide

english-guide

https://www.google.com/#q=podcast+transcript+english

http://amateurtraveler.com/tag/podcast-transcript/

http://www.english-guide.org/category/listening/travel

	http://learnenglishteens.britishcouncil.org/skills/listening-skills-practice

http://www.henry4school.fr/Travelling/travel/listening.htm

http://linkengpark.com/?s=travel&searchsubmit=

#ebook download

http://it-ebooks.directory/book-1934356808.html

http://it-ebooks.info/book/3121/

#Automation book
https://books.google.com.vn/books?id=ryVM-XTNiI0C&pg=PA373&lpg=PA373&dq=%22experiences+of+test+automation%22+pdf&source=bl&ots=UIo7tRrlhs&sig=2i6JaC3m7QFT2VIYrHeMuF9hrJA&hl=vi&sa=X&redir_esc=y#v=onepage&q&f=false



#Requirement for Design Framework

http://www.oracle.com/technetwork/articles/entarch/shrivastava-automated-frameworks-1692936.html

#Action Builder

http://www.rubydoc.info/gems/selenium-webdriver/2.2.0/Selenium/WebDriver/ActionBuilder

#Javascript



#Book

cucumber recipes automate anything with bdd tools and techniques

   Cucumber Recipes.pdf

The Cucumber Book Behaviour-Driven Development for Testers and Developers

#Using Tesseract with Selenium WebDriver for checking text on images using OCR

#Install

http://www.guru99.com/cucumber-installation.html

#Folder

C:\Ruby22-x64\cucumbertest

C:\Ruby22-x64\cucumbertest\suit1

C:\Ruby22-x64\cucumbertest\suit1\config

cucumber.yml

C:\Ruby22-x64\cucumbertest\suit1\features

bank.feature

C:\Ruby22-x64\cucumbertest\suit1\features\step_definitions

bank_steps.rb

C:\Ruby22-x64\cucumbertest\suit1\features\support

env.rb

#Jenkins

Execute Windows Batch Command

cd C:\Ruby22-x64\cucumbertest\suit1

C:\Ruby22-x64\bin\cucumber.bat features/bank_sel_compound.feature --format html --out reports.html

#selenium

gem install selenium-webdriver

#watir:

gem install --no-ri --no-rdoc watir-webdriver

gem install rhc

#rtf
gem install rtf

cucumber -f RtfFormatter first.feature > report.rtf

#ruby install perceptualdiff

gem install rpdiff

#Sample

https://blog.codecentric.de/en/2013/08/cucumber-setup-basics/

https://github.com/cucumber/cucumber/wiki/Cucumber-Backgrounder

#install run parallel
gem install parallel_tests

#config report

create C:\Ruby22-x64\cucumbertest\suit1\config\cucumber.yml
Put cucumber.yml contents
default: --format html --out report<%= ENV['TEST_ENV_NUMBER'] %>.html


#Remote Webdriver
Selenium standalone server

D:\java\selenium>java -jar selenium-server-standalone-2.53.1.jar




#Run


cd C:\Ruby22-x64\cucumbertest\suit1
#run private feature
cucumber features/bank.feature --format html --out reports.html
#run paralell features
parallel_cucumber features



cd C:\Ruby22-x64\cucumbertest\suit1

cucumber features --format html --out reports.html

cucumber -f RtfFormatter > report.rtf

cucumber bank.feature

cucumber features/bank.feature

cucumber bank.feature
cucumber features/bank.feature --format html --out reports.html

cucumber drawing.feature --format html --out reports.html

ruby.rb
python python.py

#Theory



https://en.wikipedia.org/wiki/Cucumber_(software)#Gherkin_.28Language.29

https://github.com/cucumber

https://github.com/cucumber/gherkin


#Ruby

	###Basic
http://learnrubythehardway.org/book/
	###Advance
http://ruby-doc.com/docs/ProgrammingRuby/
http://www.rubyist.net/~slagell/ruby/
	###Class
http://ruby-doc.org/core-2.2.0/doc/syntax/assignment_rdoc.html
	###Other
https://en.wikibooks.org/wiki/Ruby_Programming/Syntax/Operators

http://ruby-doc.org/core-2.1.2/File.html

http://www.tutorialspoint.com/ruby/ruby_classes.htm

http://rubylearning.com/satishtalim/features.html

##Concurrency

https://books.google.com.vn/books?id=bJkznhZBG6gC&pg=PA745&lpg=PA745&dq=ruby+multithreading+book&source=bl&ots=AmO-f5tYRK&sig=9t6udFoakqIYhyIirBuPnPve-8o&hl=en&sa=X&redir_esc=y#v=onepage&q=ruby%20multithreading%20book&f=false

##Design Pattern

https://github.com/nslocum/design-patterns-in-ruby

#Sqllite3

http://www.skorks.com/2009/08/installing-and-using-sqlite-with-ruby-on-windows/

gem install sqlite3-ruby


#Cucumber Regular Expression

http://agileforall.com/wp-content/uploads/2011/08/Cucumber-Regular-Expressions-Cheat-Sheet.pdf

#AutoIT

gem install au3

http://www.rubydoc.info/gems/au3/0.1.2/AutoItX3/Window

#RESPECT Expectation

https://github.com/rspec/rspec-expectations