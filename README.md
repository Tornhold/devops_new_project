Currently project has two branches:
    main
    development

To switch betwwen them you should use command:
    git switch <branch-name>
Ex. to switch to the development branch:
    git switch development

Workflow of work using git:
    1: check your branch with
        git branch --show-current
    2: do the task, write the code, tests.
    3(optional): check your changes
        git status
    4: stage changes
        git add <filename1 filename 2 ...> OR git add . (add all)
    5: commit changes
        git commit -m "message you want to send"
        ex.: git commit -m "TASK-FEATURE:1042 Add instructions to readme.md"
    6: TO BE CONTINUE...