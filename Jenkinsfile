pipeline {
    agent any

    options {
        // Si el pipeline tarda más de 30 min algo está mal
        timeout(time: 30, unit: 'MINUTES')
        // Muestra timestamps en los logs
        timestamps()
    }

    stages {

        stage('Build') {
            steps {
                echo '=== Construyendo imagen Docker ==='
                sh 'cd /home/repo && make build'
            }
        }

        stage('Pruebas Unitarias') {
            steps {
                echo '=== Corriendo pruebas unitarias ==='
                sh 'cd /home/repo && make test-unit'
            }
            post {
                always {
                    echo 'Resultados en: /home/repo/results/unit_result.html'
                }
                failure {
                    echo 'FALLO en pruebas unitarias — revisar el código'
                }
            }
        }

        stage('Pruebas BDD') {
            steps {
                echo '=== Corriendo pruebas de comportamiento ==='
                sh 'cd /home/repo && make test-behavior'
            }
            post {
                failure {
                    echo 'FALLO en pruebas BDD — revisar los escenarios'
                }
            }
        }

        stage('Pruebas API') {
            steps {
                echo '=== Corriendo pruebas de API ==='
                sh 'cd /home/repo && make test-api'
            }
            post {
                failure {
                    echo 'FALLO en pruebas de API — revisar los endpoints'
                }
            }
        }

        stage('Análisis de Calidad') {
            steps {
                echo '=== Corriendo pylint ==='
                sh 'cd /home/repo && make pylint'
            }
            post {
                failure {
                    echo 'FALLO en análisis de calidad — revisar el código'
                }
            }
        }

        stage('Despliegue') {
            // Solo despliega si estamos en la rama main
            when {
                branch 'main'
            }
            steps {
                echo '=== Todo verde — desplegando la aplicación ==='
                sh 'docker stop apiserver || true'
                sh 'cd /home/repo && make server &'
                echo '=== Aplicación desplegada en http://localhost:5001 ==='
            }
        }
    }

    post {
        success {
            echo '=================================='
            echo 'PIPELINE EXITOSO — Código aprobado'
            echo '=================================='
        }
        failure {
            echo '========================================'
            echo 'PIPELINE FALLIDO — No se desplegó nada'
            echo 'Revisar los logs y corregir el error'
            echo '========================================'
        }
    }
}
