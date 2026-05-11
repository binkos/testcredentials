pipeline {
    agent any

    parameters {
        choice(name: 'FLAVOR', choices: ['staging', 'production'], description: 'Product flavor to build')
        choice(name: 'BUILD_TYPE', choices: ['release', 'debug'], description: 'Build type')
        string(name: 'VERSION_CODE', defaultValue: '1', description: 'Version code (integer)')
        string(name: 'VERSION_NAME', defaultValue: '1.0.0', description: 'Version name (semver)')
        string(name: 'VERSION_MAJOR', defaultValue: '1', description: 'Version major')
        string(name: 'VERSION_MINOR', defaultValue: '0', description: 'Version minor')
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
                script {
                    def flavor = params.FLAVOR
                    def prefix = (flavor == 'staging') ? 'STAGE_' : 'PROD_'
                    def verCode = params.VERSION_CODE
                    def verName = params.VERSION_NAME

                    sh """
                        #!/bin/bash
                        set -e

                        FLAVOR="${flavor}"
                        PREFIX="${prefix}"
                        CREDS="credentials-repo/${flavor}"
                        GRADLE_PROPS="SampleApp/gradle.properties"

                        # --- signing ---
                        cp credentials-repo/signing/release.keystore SampleApp/release.keystore
                        chmod 600 SampleApp/release.keystore

                        cp credentials-repo/signing/keystore.properties SampleApp/keystore.properties
                        chmod 600 SampleApp/keystore.properties

                        # --- google-services.json ---
                        cp "\${CREDS}/google-services.json" "SampleApp/app/src/${flavor}/google-services.json"
                        chmod 600 "SampleApp/app/src/${flavor}/google-services.json"

                        # --- helper: read a secret file and patch gradle.properties ---
                        patch_prop() {
                            local FILE_KEY="\$1"
                            local PROP_KEY="\$2"
                            local FILE="\${CREDS}/\${FILE_KEY}"

                            if [ -f "\${FILE}" ]; then
                                VALUE=\$(tr -d '\\n' < "\${FILE}" | tr -d '\\r')
                                if [ "\$(uname)" = "Darwin" ]; then
                                    sed -i '' "s|^\${PROP_KEY}=.*|\${PROP_KEY}=\${VALUE}|" "\${GRADLE_PROPS}"
                                else
                                    sed -i "s|^\${PROP_KEY}=.*|\${PROP_KEY}=\${VALUE}|" "\${GRADLE_PROPS}"
                                fi
                            fi
                        }

                        # --- Secrets ---
                        patch_prop "maps-api-key"                  "\${PREFIX}MAPS_API_KEY"
                        patch_prop "facebook-client-token"         "\${PREFIX}FACEBOOK_CLIENT_TOKEN"
                        patch_prop "branch-key-live"               "\${PREFIX}BRANCH_KEY_LIVE"
                        patch_prop "branch-key-test"               "\${PREFIX}BRANCH_KEY_TEST"
                        patch_prop "amplitude-api-key"             "\${PREFIX}AMPLITUDE_API_KEY"
                        patch_prop "app-metrica-api-key"           "\${PREFIX}APP_METRICA_API_KEY"
                        patch_prop "app-metrica-post-api-key"      "\${PREFIX}APP_METRICA_POST_API_KEY"
                        patch_prop "pushwoosh-api-token"           "\${PREFIX}PUSHWOOSH_API_TOKEN"
                        patch_prop "oauth-web-client-id"           "\${PREFIX}OAUTH_WEB_CLIENT_ID"

                        # --- Semi-sensitive IDs ---
                        patch_prop "facebook-app-id"               "\${PREFIX}FACEBOOK_APP_ID"
                        patch_prop "pushwoosh-app-id"              "\${PREFIX}PUSHWOOSH_APP_ID"
                        patch_prop "fcm-sender-id"                 "\${PREFIX}FCM_SENDER_ID"

                        # --- Env-specific config ---
                        patch_prop "b2c-api-url"                   "\${PREFIX}B2C_API_URL"
                        patch_prop "b2c-sse-url"                   "\${PREFIX}B2C_SSE_URL"
                        patch_prop "b2c-socket-url"                "\${PREFIX}B2C_SOCKET_URL"
                        patch_prop "b2c-calls-sse-url"             "\${PREFIX}B2C_CALLS_SSE_URL"
                        patch_prop "b2c-live-streaming-sse-url"    "\${PREFIX}B2C_LIVE_STREAMING_SSE_URL"
                        patch_prop "b2c-web-login-url"             "\${PREFIX}B2C_WEB_LOGIN_URL"
                        patch_prop "b2c-incidents-url"             "\${PREFIX}B2C_INCIDENTS_URL"
                        patch_prop "b2b-router-url"                "\${PREFIX}B2B_ROUTER_URL"
                        patch_prop "white-bird-url"                "\${PREFIX}WHITE_BIRD_URL"
                        patch_prop "web-auth-redirect-uri"         "\${PREFIX}WEB_AUTH_REDIRECT_URI"
                        patch_prop "web-auth-redirect-host"        "\${PREFIX}WEB_AUTH_REDIRECT_HOST"
                        patch_prop "b2b-deeplink-domain"           "\${PREFIX}B2B_DEEPLINK_DOMAIN"
                        patch_prop "data-scheme"                   "\${PREFIX}DATA_SCHEME"
                        patch_prop "file-provider-authority"       "\${PREFIX}FILE_PROVIDER_AUTHORITY"
                        patch_prop "deep-links-uri-scheme"         "\${PREFIX}DEEP_LINKS_URI_SCHEME"
                        patch_prop "app-name-global"               "\${PREFIX}APP_NAME_GLOBAL"
                        patch_prop "branch-default-link-domain"    "\${PREFIX}BRANCH_DEFAULT_LINK_DOMAIN"
                        patch_prop "branch-deprecated-link-domain" "\${PREFIX}BRANCH_DEPRECATED_LINK_DOMAIN"
                        patch_prop "branch-alternate-link-domain"  "\${PREFIX}BRANCH_ALTERNATE_LINK_DOMAIN"
                        patch_prop "branch-test-mode"              "\${PREFIX}BRANCH_TEST_MODE"

                        chmod 600 "\${GRADLE_PROPS}"

                        # --- version code / name ---
                        if [ "\$(uname)" = "Darwin" ]; then
                            sed -i '' \
                                -e "s|versionCode [0-9].*|versionCode ${verCode}|" \
                                -e 's|versionName ".*"|versionName "${verName}"|' \
                                SampleApp/app/build.gradle
                        else
                            sed -i \
                                -e "s|versionCode [0-9].*|versionCode ${verCode}|" \
                                -e 's|versionName ".*"|versionName "${verName}"|' \
                                SampleApp/app/build.gradle
                        fi
                    """
                }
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
