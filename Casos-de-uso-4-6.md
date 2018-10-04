<table>
  <tr>
    <th><span style="font-weight:700">Código y Nombre de caso de uso</span></th>
    <th>CU-004 Crear Fase</th>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Breve descripción</b></span></td>
    <td>Define la creación de una fase de experimentación</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujo de eventos</b></span></td>
    <td>El actor especifica el numero de fase, la cantidad de estímulos por cada iteración en la fase, la cantidad de iteraciones (ensayos) en la fase, los estímulos a revelar aleatoriamente, las asociaciones correctas entre estímulos y el comportamiento de la aplicación en caso de equivocaciones por parte del sujeto en la fase. </td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujo básico</b></span></td>
    <td>
      <ol>
        <li>El usuario selecciona la opción de creación de fase</li>
        <li>El usuario diligencia el número de fase</li>
        <li>El usuario diligencia la cantidad de estímulos por fase</li>
        <li>El usuario diligencia la cantidad de iteraciones (ensayos) por fase</li>
        <li>El usuario diligencia la serie de estímulos a revelar de forma aleatoria por fase.</li>
        <li>El usuario diligencia las asociaciones correctar entre estímulos presentes en la fase.</li>
        <li>El usuario selecciona el comportamiento de la aplicación en caso de presentarse un número de equivocaciones  por parte del sujeto de experimentación (reinicio de fase, retroceder o devolver fase).</li>
        <li>El sistema almacena el registro de configuración de la fase de experimentación</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujos alternativos</b></span></td>
    <td>
      <ol>
        <li>
          <ol>
            <li>El usuario no diligencia el número de fase, la cantidad de ensayos, el conjunto de estímulos a revelar, las asociaciones entre estímulos, etc. </li>
            <li>El usuario selecciona la opción de guardar.</li>
            <li>El sistema muestra un mensaje informando al usuario que hay información faltante o no diligenciada y no almacena el registro</li>
          </ol>
        </li>
        <li>
          <ol>
            <li>El usuario diligencia un número de fase que ya existe</li>
            <li>El usuario selecciona la opción de guardar</li>
            <li>El sistema muestra un mensaje informando al usuario que el número de fase ya está en uso y no almacena el registro</li>
          </ol>
        </li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Requisitos especiales</b></span></td>
    <td>El usuario tiene autorización para configuración de fase de experimentación</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Condiciones previas</b></span></td>
    <td>El usuario seleccionó la opción de crear fase de experimentación</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Condiciones posteriores</b></span></td>
    <td>La fase queda registrada en el sistema junto con su configuración</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Puntos de ampliación</b></span></td>
    <td>No aplica</td>
  </tr>
</table>

<table>
  <tr>
    <th><span style="font-weight:700">Código y Nombre de caso de uso</span></th>
    <th>CU-005 Ejecutar experimento</th>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Breve descripción</b></span></td>
    <td>Define el proceso de ejecución del experimento</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujo de eventos</b></span></td>
    <td>El actor inicia el proceso de ejecución del experimento mediante la interacción con la aplicación </td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujo básico</b></span></td>
    <td>
      <ol>
        <li>El usuario selecciona la opción de inicio de ejecución de experimento</li>
        <li>El sistema valida la configuración del experimiento, proceso que consiste en verificar que exista al menos una 
        fase y que esta tenga al menos dos ensayos y un conjunto de estímulos con al menos 4 elementos asociados en cada 
        ensayo. 
       </li>
        <li>En caso de superar las verificaciones, desencadena el inicio del experimento, solicitando la selección de grupo y datos del sujeto.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujos alternativos</b></span></td>
    <td>
      <ol>
        <li>
          <ol>
            <li>El usuario intenta ejecutar el experimento </li>
            <li>El sistema verifica la configuración del experimento y encuentra que es incorrecta.</li>
            <li>El sistema muestra un mensaje informando al usuario que hay información faltante o no diligenciada y ejecuta la operación de inicio del experimento.</li>
          </ol>
        </li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Requisitos especiales</b></span></td>
    <td>El usuario tiene autorización para iniciar la ejecución del experimento.</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Condiciones previas</b></span></td>
    <td>El usuario seleccionó la opción de inicio de ejecución del experimento</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Condiciones posteriores</b></span></td>
    <td>Se da inicio a la ejecución del experimento</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Puntos de ampliación</b></span></td>
    <td>No aplica</td>
  </tr>
</table>


<table>
  <tr>
    <th><span style="font-weight:700">Código y Nombre de caso de uso</span></th>
    <th>CU-006 Ejecutar fase</th>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Breve descripción</b></span></td>
    <td>Define el proceso de ejecución de una fase dentro de un experimento</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujo de eventos</b></span></td>
    <td>El actor desencadena la ejecución de una fase dentro del experimiento </td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujo básico</b></span></td>
    <td>
      <ol>
        <li>Con el experimento iniciado, el sistema ejecuta automáticamente la primera fase de ensayos de acuerdo con la configuración existente previamente verificada.</li>
        <li>El usuario interactúa con la aplicación en la fase iniciada, asociando un estímulo inicial con otro dentro de un conjunto de estímulos posibles, tantos ensayos tenga la fase.</li>

      </ol>
    </td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujos alternativos</b></span></td>
    <td>
      <ol>
        <li>
          <ol>
            <li>El usuario falla en la asociación de estimulos repetidas veces.  </li>
            <li>El sistema reinicia la fase o redirecciona (devuelve) al usuario a una fase previa.</li>
            <li>El sistema muestra un mensaje informando al usuario que se ha superado el número máximo de intentos y ejecuta la operación de reinicio de fase o redirección a fase previa.</li>
          </ol>
        </li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Requisitos especiales</b></span></td>
    <td>El usuario tiene autorización para iniciar la ejecución del experimento.</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Condiciones previas</b></span></td>
    <td>El usuario seleccionó la opción de inicio de ejecución del experimento, se superó el proceso de verificación y la fase inició permitiendo la interacción con el usuario en cada ensayo.</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Condiciones posteriores</b></span></td>
    <td>Se da inicio a la ejecución de la fase y el actor interactua con la aplicación asociando los estímulos en cada ensayo.</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Puntos de ampliación</b></span></td>
    <td>No aplica</td>
  </tr>
</table>
