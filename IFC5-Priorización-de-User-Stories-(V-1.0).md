# Propósito
* Identificar dependencias entre user stories para saber cuáles implementar primero
* Identificar el trabajo que se tiene que hacer por iteración
* Calcular la cantidad de esfuerzo que tomaría la implementación de cada user story

# Criterios de entrada
* Lista de user stories
* Valor por parte del cliente a módulos del sistema
* Los P.O's tienes que estar presentes
* Herramientas que ayuden a la priorización de las user stories, como calculadora y pizarrón

# Tabla de especificación
<table>
    <thead>
        <tr>
            <td>
                <h3>Fase</h3>
            </td>
            <td>
                <h3>Pasos</h3>
            </td>
            <td>
                <h3>P.A</h3>
            </td>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>
                1.- Preparación
            </td>
            <td>
                <ul>
                    <li>Revisar documentación que pueda ayudar a un mejor entendimiento del sistema
                       <ul>
                         <li>Diagramas</li>
                         <li>Reglas de negocio</li>
                         <li>Visión del proyecto que tiene el cliente</li>
                         <li>etc.</li>
                       </ul>
                    </li>
                </ul>
            </td>
            <td>
                 Vacío
            </td>
        </tr>
        <tr>
            <td>
                2.- Análisis
            </td>
            <td>
                <ul>
                    <li>Usando la herramienta de valoración responder a las siguientes preguntas para cada user story
                       <ul>
                         <li>¿Qué tan importante es la user story para el cliente?</li>
                         <li>¿Qué tan difícil es de implementar?</li>
                         <li>Checar dependencias en base a:
                                <ul>
                                     <li>1.- ¿Qué tantas otras user stories dependen de esta?</li>
                                     <li>2.- ¿Qué tantas dependecias a otras user stories tiene?</li>
                                </ul>
                         </li>
                         <li>¿Qué tanto se va a usar?</li>
                         <li>¿Qué pasa si no está disponible?</li>
                         <li>¿Cuáles tienen más riesgo técnico?</li>
                       </ul>
                    </li>
                    <li>Los criterios de puntaje para cada pregunta se valorarán del 0 al 1 y para cada user story se 
sumarán los puntajes para obtener un valor de prioridad final</li>
                    <li>Para calcular los puntajes se tomarán los siguientes criterios:
                        <ul>
                            <li>Pregunta con respuesta sí o no (y variantes): 
                                <ul>
                                   <li>Sí: 1 punto</li>
                                   <li>No: 0 puntos</li>
                                </ul>
                            </li>
                            <li>Para preguntas de respuestas que no son de sí o no, se tomará como base la opinión de los PO's</li>
                        </ul>
                    </li>
                </ul>
            </td>
            <td>
                 Vacío
            </td>
        </tr>
        <tr>
            <td>
                3.- Reacomodo
            </td>
            <td>
                <ul>
                    <li>Con el valor de prioridad final obtenido en la fase de análisis, se procederá a reacomodar la lista de prioridades de user stories de mayor a menor</li>
                    <li>Si dos user stories tienen el mismo puntaje, se tomará como de mayor relevancia la que se ocupe para desbloquear más user stories</li>
                    <li>Si una user story tiene un puntaje alto de prioridad pero se ocupa otra para poderse realizar, la otra user story tendrá por ende que priorizarse primero para poder desbloquear la de mayor puntaje</li>
                </ul>
            </td>
            <td>
                 Vacío
            </td>
        </tr>
    </tbody>
</table>

# Resultado
* Lista de user stories ordenadas por prioridad