@library('jenkins-pipeline') _ 

// Fix: Added '=' and changed internal assignments to ':'
def configMap = [
    name: "asif",
    role: "devops-engineer",
    project: "e-commrence",
    component: "user"
]

if (env.BRANCH_NAME.equalsIgnoreCase('main')){
    echo "pipeline"
}
else {
    pipeline(configMap)
}
