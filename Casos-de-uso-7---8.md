<table>
  <tr>
    <td><span style="font-weight:700"><b>Código y Nombre de caso de uso</b></span></td>
    <td>CU-007 Reiniciar fase</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Breve descripción</b></span></td>
    <td>Define el reinicio de una fase de un experimento en particular para un experimento especifico.</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujo de eventos</b></span></td>
    <td>Una vez se realice un numero de intentos predeterminados por el usuario y falle la fase se debe reiniciar para 
        permitir un nuevo intento.</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujo básico</b></span></td>
    <td>1.	El administrador parametriza el número de intentos antes de que se reinicie la fase.<br>
        2.	El usuario realiza los intentos permitidos para que el sistema lance automáticamente el reinicio de la fase.<br>
        3.	El sistema reinicia la fase.<br>
        4.	El usuario ejecuta nuevamente su intento.<br>
</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujos alternativos</b></span></td>
    <td>
1.<br>	
I.	El Administrador no parametriza el número máximo de intentos para cada fase.<br>
II.	El sistema valida si la fase se debe reinicia automáticamente.<br>
III.	El sistema asigna un numero de intentos por defecto.<br>
IV.	Se reinicia la fase una vez alcanzado el límite máximo de eventos.<br>
2.	<br>
I.	El administrador configura la fase para que no se reinicie. <br>
II.	El usuario puede ejecutar los intentos que sean necesarios para culminar la fase.<br>
III.	La fase se cierra sin ser reiniciada.<br>
</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Requisitos especiales</b></span></td>
    <td>Solamente se reinicia la fase si el usuario configura la fase con esta característica en un momento previo./td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Condiciones previas</b></span></td>
    <td>Configurar la fase con reinicio automático y el numero de intentos posibles antes de realizar el reinicio.</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Condiciones posteriores</b></span></td>
    <td>Se ejecute nuevamente la fase que fue reiniciada.</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Puntos de ampliación</b></span></td>
    <td>CU-006 Ejecutar fase</td>
  </tr>
</table>

<table>
  <tr>
    <td><span style="font-weight:700"><b>Código y Nombre de caso de uso</b></span></td>
    <td>CU-008 Devolver Fase</td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Breve descripción</b></span></td>
    <td></td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujo de eventos</b></span></td>
    <td></td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujo básico</b></span></td>
    <td></td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Flujos alternativos</b></span></td>
    <td></td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Requisitos especiales</b></span></td>
    <td></td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Condiciones previas</b></span></td>
    <td></td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Condiciones posteriores</b></span></td>
    <td></td>
  </tr>
  <tr>
    <td><span style="font-weight:700"><b>Puntos de ampliación</b></span></td>
    <td></td>
  </tr>
</table>