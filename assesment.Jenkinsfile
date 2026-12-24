pipeline {
    agent { label 'linux-lab' }

    parameters {
        string(name: 'OWNER', defaultValue: 'user19', description: 'Your lab username')
        string(name: 'APP_PORT', defaultValue: '9003', description: 'Your assigned app port')
    }

    environment {
        TARBALL = "sre-lab-${params.OWNER}-${env.BUILD_NUMBER}.tar.gz"
        SHA_FILE = "sre-lab-${params.OWNER}-${env.BUILD_NUMBER}.tar.gz.sha256"
    }

    stages {

        stage('Test') {
            steps {
                sh '''
                    python3 -m venv .venv
                    . .venv/bin/activate

                    pip install -r requirements.txt coverage pytest

                    coverage run --source=app -m unittest discover -p "test_*.py"

                    coverage xml -o coverage.xml
                    coverage report
                '''
            }
        }

        stage('Package') {
            steps {
                sh '''
                    tar -czf "$TARBALL" app.py requirements.txt Dockerfile

                    sha256sum "$TARBALL" > "$SHA_FILE"

                    cat "$SHA_FILE"

                    ls -lh "$TARBALL" "$SHA_FILE"
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: '*.tar.gz,*.sha256,coverage.xml', allowEmptyArchive: true
        }
    }
}
