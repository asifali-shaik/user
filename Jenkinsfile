@library('jenkins-pipeline') _ 

def configMap [
    name : "asif",
    role : "devops-engineer",
    project : "e-commrence",
    component : "user"
]

if (env.BRANCH_NAME.equalsIgnoreCase('main')){
    echo "pipeline"
}
else{
    pipeline(configMap)
}