
pipeline {
    agent any

    stages {
        stage('Install dependencies') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/pip install --upgrade pip
                    .venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Django tests') {
            steps {
                sh '''
                    .venv/bin/python manage.py check
                    .venv/bin/python manage.py test
                '''
            }
        }

        stage('Build documentation') {
            steps {
                sh '''
                    .venv/bin/mkdocs build
                    .venv/bin/python -c "import shutil; shutil.make_archive('docs-site', 'zip', 'site')"
                '''
                archiveArtifacts artifacts: 'docs-site.zip'
            }
        }
    }
}
