Tasks to answer in your own README.md that you submit on Canvas:

1.  See logger.log, why is it different from the log to console?
answer: logger.log is different from the console output becuase the logger functions print different information to the logger.log file

1.  Where does this line come from? FINER org.junit.jupiter.engine.execution.ConditionEvaluator logResult Evaluation of condition [org.junit.jupiter.engine.extension.DisabledCondition] resulted in: ConditionEvaluationResult [enabled = true, reason = '@Disabled is not present']
answer: this line comes from the j-Unit tester.java file because the junit test is not disabled. 

1.  What does Assertions.assertThrows do?
answer: Assertions.assertThrows verifies that a certain block of code actually throws an expected exception

1.  See TimerException and there are 3 questions
    1.  What is serialVersionUID and why do we need it? (please read on Internet)
    answer: serialVersionUID defines the version of the exception we are using. This helps Java to determine which exception were thrown by which version of our program in our logger

    2.  Why do we need to override constructors?
    answer: overriding constructors is useful when you are extending a class and adding additional functionality to the constructor that the original constructor did not take into account.

    3.  Why we did not override other Exception methods?	
    answer: other excpetion methods were not overriden because we were not intending on having to call them. There's no reason to override a method you don't plan on using

1.  The Timer.java has a static block static {}, what does it do? (determine when called by debugger)
   answer: the timer.java static block serves to initialize the Timer class before any class instance is declared. This ensures that the class is properly initalized before any code runs.
1.  What is README.md file format how is it related to bitbucket? (https://confluence.atlassian.com/bitbucketserver/markdown-syntax-guide-776639995.html)
answer: a README.md file is a file that is meant to be read before executing a project. It helps explain what the code does
1.  Why is the test failing? what do we need to change in Timer? (fix that all tests pass and describe the issue)
answer: fixed

1.  What is the actual issue here, what is the sequence of Exceptions and handlers (debug)
answer: some of the edge cases weren't being handled correctly

1.  Make a printScreen of your eclipse JUnit5 plugin run (JUnit window at the bottom panel) 
answer: done

1.  Make a printScreen of your eclipse Maven test run, with console
answer: done

1.  What category of Exceptions is TimerException and what is NullPointerException
answer: TimerException is a user-defined excpetion and NullPointerException is a generic exception

1.  Push the updated/fixed source code to your own repository.
answer: done
