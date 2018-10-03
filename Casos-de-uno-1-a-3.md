<table>
  <tr>
    <th><span style="font-weight:700">Código y Nombre de caso de uso</span></th>
    <th>CU-001 Crear grupos</th>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Breve descripción</b></span></td>
    <td>Define la creación de los diferentes grupos de sujetos que utilizarán las aplicaciones</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujo de eventos</b></span></td>
    <td>El actor especifica el nombre del grupo, una descripción y el experimento al cual está asociado el grupo</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujo básico</b></span></td>
    <td>
      <ol>
        <li>El usuario selecciona la opción de crear grupo</li>
        <li>El usuario diligencia el nombre y descripción del grupo</li>
        <li>El usuario selecciona el experimento al cual estará vinculado el grupo</li>
        <li>El usuario selecciona la opción de guardar</li>
        <li>El sistema almacena el registro</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujos alternativos</b></span></td>
    <td>
      <ol>
        <li>
          <ol>
            <li>El usuario no diligencia el nombre y/o descripción del grupo o no selecciona el experimento al cual está vinculado</li>
            <li>El usuario selecciona la opción de guardar</li>
            <li>El sistema muestra un mensaje informando al usuario que hay campos que no fueron diligenciados y no almacena el registro</li>
          </ol>
        </li>
        <li>
          <ol>
            <li>El usuario diligencia un nombre de grupo que ya existe</li>
            <li>El usuario selecciona la opción de guardar</li>
            <li>El sistema muestra un mensaje informando al usuario que el nombre asignado al grupo ya está en uso y no almacena el registro</li>
          </ol>
        </li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Requisitos especiales</b></span></td>
    <td>El usuario tiene autorización para creación de grupos</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Condiciones previas</b></span></td>
    <td>El usuario seleccionó la opción de crear grupo</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Condiciones posteriores</b></span></td>
    <td>El grupo queda registrado en el sistema</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Puntos de ampliación</b></span></td>
    <td>No aplica</td>
  </tr>
</table>
<table>
  <tr>
    <th><span style="font-weight:700">Código y Nombre de caso de uso</span></th>
    <th>CU-002 Crear sujeto de experimentación</th>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Breve descripción</b></span></td>
    <td>Define la creación de los sujetos sobre los cuales se harán los experimentos</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujo de eventos</b></span></td>
    <td>El actor especifica el nombre del sujeto, una descripción y el grupo o grupos al cual estará vinculado el sujeto</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujo básico</b></span></td>
    <td>
      <ol>
        <li>El usuario selecciona la opción de crear sujeto de experimentación</li>
        <li>El usuario diligencia el nombre y descripción del sujeto</li>
        <li>El usuario añade el sujeto a el grupo o grupos de experimentación a los cuales estará vinculado el sujeto</li>
        <li>El usuario selecciona la opción de guardar</li>
        <li>El sistema almacena el registro</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujos alternativos</b></span></td>
    <td>
      <ol>
        <li>
          <ol>
            <li>El usuario no diligencia el nombre y/o descripción del sujeto o no selecciona ningún grupo al cual estará vinculado</li>
            <li>El usuario selecciona la opción de guardar</li>
            <li>El sistema muestra un mensaje informando al usuario que hay campos que no fueron diligenciados y no almacena el registro</li>
          </ol>
        </li>
        <li>
          <ol>
            <li>El usuario diligencia un nombre de sujeto que ya existe</li>
            <li>El usuario selecciona la opción de guardar</li>
            <li>El sistema muestra un mensaje informando al usuario que el nombre asignado al sujeto ya está en uso y no almacena el registro</li>
          </ol>
        </li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Requisitos especiales</b></span></td>
    <td>El usuario tiene autorización para creación de sujetos de experimentación</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Condiciones previas</b></span></td>
    <td>El usuario seleccionó la opción de crear sujeto</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Condiciones posteriores</b></span></td>
    <td>El sujeto queda registrado en el sistema</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Puntos de ampliación</b></span></td>
    <td>No aplica</td>
  </tr>
</table>
<table>
  <tr>
    <th><span style="font-weight:700">Código y Nombre de caso de uso</span></th>
    <th>CU-003 Crear experimento</th>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Breve descripción</b></span></td>
    <td>Define la creación de los diferentes experimentos</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujo de eventos</b></span></td>
    <td>El actor especifica el nombre del experimento, la naturaleza, el proposito y una descripción</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujo básico</b></span></td>
    <td>
      <ol>
        <li>El usuario selecciona la opción de crear experimento</li>
        <li>El usuario diligencia el nombre, naturaleza, proposito y descripción del experimento</li>
        <li>El usuario marca si el experimento está activo o no</li>
        <li>El usuario selecciona la opción de guardar</li>
        <li>El sistema almacena el registro</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujos alternativos</b></span></td>
    <td>
      <ol>
        <li>
          <ol>
            <li>El usuario no diligencia el nombre, naturaleza, proposito o descripción del experimento</li>
            <li>El usuario selecciona la opción de guardar</li>
            <li>El sistema muestra un mensaje informando al usuario que hay campos que no fueron diligenciados y no almacena el registro</li>
          </ol>
        </li>
        <li>
          <ol>
            <li>El usuario diligencia un nombre de experimento que ya existe</li>
            <li>El usuario selecciona la opción de guardar</li>
            <li>El sistema muestra un mensaje informando al usuario que el nombre asignado al experimento ya está en uso y no almacena el registro</li>
          </ol>
        </li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Requisitos especiales</b></span></td>
    <td>El usuario tiene autorización para creación de experimentos</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Condiciones previas</b></span></td>
    <td>El usuario seleccionó la opción de crear experimento</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Condiciones posteriores</b></span></td>
    <td>El experimento queda registrado en el sistema</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Puntos de ampliación</b></span></td>
    <td>No aplica</td>
  </tr>
</table>