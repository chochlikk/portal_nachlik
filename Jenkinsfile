// Potok portalu NachlikNet (zadanie Jenkins: portal_nachlik).
// Sciezka TEST: walidacja -> paczka -> wdrozenie -> test -> archiwizacja.
// Sciezka PROD: pobranie paczki z wybranego budowania -> zatwierdzenie -> wdrozenie -> test.

// Test po wdrozeniu wg wspolnych kryteriow (z ponowieniami).
def testPortalu(String ip, String srodowisko, String wersja) {
    withEnv(["IP=${ip}", "SRODOWISKO_OCZEKIWANE=${srodowisko}", "WERSJA_OCZEKIWANA=${wersja}"]) {
        retry(5) {
            sleep(time: 5, unit: 'SECONDS')
            sh '''
                set -e
                curl -fsS "http://$IP/" | grep -q "Nachlik"
                test "$(curl -fsS "http://$IP/health")" = "OK"
                curl -fsS "http://$IP/version.json" | python3 -c "import json,os,sys; assert json.load(sys.stdin)['build'] == os.environ['WERSJA_OCZEKIWANA']"
                curl -fsS "http://$IP/srodowisko.json" | python3 -c "import json,os,sys; assert json.load(sys.stdin)['srodowisko'] == os.environ['SRODOWISKO_OCZEKIWANE']"
                echo "Test $SRODOWISKO_OCZEKIWANE zaliczony (build $WERSJA_OCZEKIWANA)"
            '''
        }
    }
}

// Wdrozenie z rozpakowanej paczki (klucz SSH pochodzi z Jenkins Credentials).
def wdrozPaczke(String grupa) {
    sh 'rm -rf wdrozenie && mkdir wdrozenie && tar -xzf paczka.tar.gz -C wdrozenie'
    dir('wdrozenie') {
        ansiblePlaybook(
            playbook: 'wdrozenie_portalu.yml',
            inventory: 'inventory.yml',
            limit: grupa,
            credentialsId: 'deploy_ssh_nachlik'
        )
    }
}

pipeline {
    agent { label 'agent_nachlik' }

    parameters {
        choice(name: 'SRODOWISKO', choices: ['TEST', 'PROD'], description: 'Docelowe srodowisko')
        string(name: 'WERSJA', defaultValue: '', description: 'Tylko PROD: numer budowania, ktorego paczke wdrozyc')
    }

    triggers { pollSCM('H/2 * * * *') }

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout()
        copyArtifactPermission('portal_nachlik')
    }

    stages {
        stage('Pobranie kodu') {
            when { expression { params.SRODOWISKO == 'TEST' } }
            steps {
                deleteDir()
                script {
                    env.COMMIT = checkout(scm).GIT_COMMIT.take(7)
                }
            }
        }

        stage('Walidacja') {
            when { expression { params.SRODOWISKO == 'TEST' } }
            steps {
                sh 'ansible-playbook --syntax-check wdrozenie_portalu.yml'
                sh 'ansible-lint wdrozenie_portalu.yml'
            }
        }

        stage('Paczka') {
            when { expression { params.SRODOWISKO == 'TEST' } }
            steps {
                sh '''
                    printf '{\n  "build": "%s",\n  "commit": "%s",\n  "data": "%s"\n}\n' \
                        "$BUILD_NUMBER" "$COMMIT" "$(date -Iseconds)" > strona/version.json
                    cat strona/version.json
                    tar -czf paczka.tar.gz strona wdrozenie_portalu.yml zadania inventory.yml ansible.cfg
                '''
            }
        }

        stage('Wdrozenie TEST') {
            when { expression { params.SRODOWISKO == 'TEST' } }
            steps { script { wdrozPaczke('test') } }
        }

        stage('Test TEST') {
            when { expression { params.SRODOWISKO == 'TEST' } }
            steps { script { testPortalu('192.168.60.13', 'TEST', env.BUILD_NUMBER) } }
        }

        stage('Archiwizacja') {
            when { expression { params.SRODOWISKO == 'TEST' } }
            // tylko po udanym tescie - paczke maja wylacznie przetestowane budowania
            steps { archiveArtifacts artifacts: 'paczka.tar.gz', fingerprint: true }
        }

        stage('Pobranie paczki') {
            when { expression { params.SRODOWISKO == 'PROD' } }
            steps {
                deleteDir()
                // pollSCM porownuje repozytorium z kodem pobranym przez OSTATNIE budowanie.
                // Bez tego pobrania po promocji na PROD automatyczne wdrozenie TEST przestaje dzialac.
                dir('repo') { checkout(scm) }
                script {
                    if (!(params.WERSJA ==~ /[0-9]+/)) {
                        error('Parametr WERSJA musi byc numerem budowania - przerywam.')
                    }
                    try {
                        copyArtifacts(projectName: env.JOB_NAME, selector: specific(params.WERSJA), filter: 'paczka.tar.gz')
                    } catch (e) {
                        error("Brak paczki z budowania #${params.WERSJA} (budowanie nieudane lub nie istnieje) - przerywam.")
                    }
                    env.COMMIT = sh(returnStdout: true, script: '''
                        tar -xzOf paczka.tar.gz strona/version.json | python3 -c "import json,sys; print(json.load(sys.stdin)['commit'])"
                    ''').trim()
                }
            }
        }

        stage('Zatwierdzenie') {
            when { expression { params.SRODOWISKO == 'PROD' } }
            steps {
                input message: "Wdrozyc na PROD paczke z budowania #${params.WERSJA} (commit ${env.COMMIT})?", ok: 'Wdroz'
            }
        }

        stage('Wdrozenie PROD') {
            when { expression { params.SRODOWISKO == 'PROD' } }
            steps { script { wdrozPaczke('prod') } }
        }

        stage('Test PROD') {
            when { expression { params.SRODOWISKO == 'PROD' } }
            steps { script { testPortalu('192.168.60.14', 'PROD', params.WERSJA) } }
        }
    }

    post {
        failure {
            mail to: env.EMAIL_ALARM,
                 subject: "BLAD: ${env.JOB_NAME} - budowanie #${env.BUILD_NUMBER}",
                 body: "Zadanie: ${env.JOB_NAME}\nBudowanie: #${env.BUILD_NUMBER}\nLogi: ${env.BUILD_URL}console\n"
        }
    }
}
