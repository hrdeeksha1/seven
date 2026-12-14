pipeline{
  agent any

  stages{
    stage('1. checkout code'){
      steps{
         echo 'pulling code from git repo'
        checkout scm
      }
    }

    stage('build and excete script'){
      steps{
        echo 'running first.py'
        bat '"C:\\Users\\DELL\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" first.py'
      }
    }

    stage('code stability check'){
      steps{
        echo 'verifying pipline execution'
        bat 'echo python script exceuted successflly'
      }
    }
  }

    post{
      success{
        echo 'SUCCESS: CI pipeline completed successfully'
      }

      failure{
        echo 'FAILURE: CI pipeline failed'
      }
    }
  }
