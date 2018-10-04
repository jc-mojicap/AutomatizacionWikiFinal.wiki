caso de uso 4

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