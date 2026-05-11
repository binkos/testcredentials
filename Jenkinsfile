pipeline {
    agent any

    parameters {
        choice(name: 'FLAVOR', choices: ['staging', 'production'], description: 'Product flavor to build')
        choice(name: 'BUILD_TYPE', choices: ['release', 'debug'], description: 'Build type')
        string(name: 'VERSION_CODE', defaultValue: '1', description: 'Version code (integer)')
        string(name: 'VERSION_NAME', defaultValue: '1.0.0', description: 'Version name (semver)')
    }

    environment {
        GRADLE_OPTS = '-Dorg.gradle.daemon=false -Xmx2g'
        CREDENTIALS_REPO = 'git@github.com:your-org/sampleapp-credentials.git'
        CREDENTIALS_BRANCH = 'main'
    }

    stages {

        stage('Clone credentials') {
            steps {
                sshagent(credentials: ['credentials-repo-deploy-key']) {
                    sh """
                        git clone --depth 1 --branch ${env.CREDENTIALS_BRANCH} \
                            ${env.CREDENTIALS_REPO} credentials-repo
                    """
                }
            }
        }

        stage('Patch secrets') {
            steps {
                sh """
                    # --- signing ---
                    cp credentials-repo/signing/release.keystore SampleApp/release.keystore
                    chmod 600 SampleApp/release.keystore

                    cp credentials-repo/signing/keystore.properties SampleApp/keystore.properties
                    chmod 600 SampleApp/keystore.properties

                    # --- google-services.json per flavor ---
                    cp credentials-repo/${params.FLAVOR}/google-services.json \
                        SampleApp/app/src/${params.FLAVOR}/google-services.json
                    chmod 600 SampleApp/app/src/${params.FLAVOR}/google-services.json

                    # --- gradle.properties: API key ---
                    MAPS_API_KEY=\$(cat credentials-repo/${params.FLAVOR}/maps-api-key | tr -d '\\n' | tr -d '\\r')

                    if [ "${params.FLAVOR}" = "staging" ]; then
                        sed -i '' \
                            -e "s|^STAGE_MAPS_API_KEY=.*|STAGE_MAPS_API_KEY=\${MAPS_API_KEY}|" \
                            SampleApp/gradle.properties
                    else
                        sed -i '' \
                            -e "s|^PROD_MAPS_API_KEY=.*|PROD_MAPS_API_KEY=\${MAPS_API_KEY}|" \
                            SampleApp/gradle.properties
                    fi

                    # --- gradle.properties: base URL ---
                    BASE_URL=\$(cat credentials-repo/${params.FLAVOR}/base-url | tr -d '\\n' | tr -d '\\r')

                    if [ "${params.FLAVOR}" = "staging" ]; then
                        sed -i '' \
                            -e "s|^STAGE_BASE_URL=.*|STAGE_BASE_URL=\${BASE_URL}|" \
                            SampleApp/gradle.properties
                    else
                        sed -i '' \
                            -e "s|^PROD_BASE_URL=.*|PROD_BASE_URL=\${BASE_URL}|" \
                            SampleApp/gradle.properties
                    fi

                    chmod 600 SampleApp/gradle.properties

                    # --- version code / name ---
                    sed -i '' \
                        -e "s|versionCode [0-9].*|versionCode ${params.VERSION_CODE}|" \
                        -e "s|versionName \".*\"|versionName \"${params.VERSION_NAME}\"|" \
                        SampleApp/app/build.gradle
                """
            }
        }

        stage('Build') {
            steps {
                sh """
                    cd SampleApp
                    ./gradlew assemble${params.FLAVOR.capitalize()}${params.BUILD_TYPE.capitalize()} --no-daemon --stacktrace
                """
            }
        }

        stage('Archive APK') {
            steps {
                archiveArtifacts(
                    artifacts: "SampleApp/app/build/outputs/apk/${params.FLAVOR}/${params.BUILD_TYPE}/*.apk",
                    fingerprint: true,
                    allowEmptyArchive: false
                )
            }
        }
    }

    post {
        always {
            echo 'Cleaning secrets from workspace...'
            sh '''
                rm -rf credentials-repo
                rm -f SampleApp/release.keystore
                rm -f SampleApp/keystore.properties
                rm -f SampleApp/app/src/staging/google-services.json
                rm -f SampleApp/app/src/production/google-services.json

                git checkout -- SampleApp/gradle.properties SampleApp/app/build.gradle
            '''
        }
        success {
            echo "Build succeeded: ${params.FLAVOR}${params.BUILD_TYPE.capitalize()}"
        }
        failure {
            echo "Build failed: ${params.FLAVOR}${params.BUILD_TYPE.capitalize()}"
        }
    }
}
