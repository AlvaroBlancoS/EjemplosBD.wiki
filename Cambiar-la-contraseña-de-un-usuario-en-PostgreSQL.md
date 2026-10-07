<html>
<body>
<p>Documentación sencilla: cómo guardar una contraseña <strong>cifrada (hash)</strong> y cómo cambiarla.</p>
<hr>
<h2>1. Ejemplo de tabla de usuarios</h2>
<pre><code class="language-sql">CREATE TABLE users (
    id            SERIAL PRIMARY KEY,
    name          VARCHAR(100) NOT NULL,
    email         VARCHAR(150) NOT NULL UNIQUE,
    password      TEXT         NOT NULL,
    created_date  TIMESTAMP    NOT NULL DEFAULT NOW(),
    updated_date  TIMESTAMP
);
</code></pre>
<h3>Columnas</h3>

Columna | Tipo | Para qué sirve
-- | -- | --
id | SERIAL | Número único. Se genera solo (1, 2, 3...).
name | VARCHAR(100) | Nombre del usuario.
email | VARCHAR(150) | Correo. Es único y sirve para encontrar al usuario.
password | TEXT | Contraseña cifrada (hash). Nunca en texto plano.
created_date | TIMESTAMP | Fecha de creación. Se rellena sola.
updated_date | TIMESTAMP | Fecha del último cambio.


<h3>Cómo se ve en la base de datos</h3>
<pre><code>$2a$10$Xk3jQ9...  (60 caracteres)
</code></pre>
<ul>
<li>Si guardas dos veces la misma contraseña, el hash será <strong>distinto</strong>. Es normal: el salt es aleatorio.</li>
<li>El hash <strong>no se puede descifrar</strong>. Solo se puede comprobar si una contraseña coincide.</li>
</ul>
<hr>
<h2>3. Comprobar la contraseña (login)</h2>
<pre><code class="language-sql">SELECT id, name
  FROM users
 WHERE email = 'ana@correo.com'
   AND password = crypt('nueva_password', password);
</code></pre>
<ul>
<li>Si devuelve una fila: la contraseña es <strong>correcta</strong>.</li>
<li>Si no devuelve nada: es <strong>incorrecta</strong>.</li>
<li>Se usa el hash guardado como salt, porque el salt ya va dentro del hash.</li>
</ul>
<hr>
<h2>4. Uso desde un programa (variables)</h2>
<p>En una aplicación, la contraseña y el email llegan como variables:</p>
<pre><code class="language-sql">UPDATE users
   SET password     = crypt(${changePassword}, gen_salt('bf', 10)),
       updated_date = NOW()
 WHERE email = ${addEmail};
</code></pre>
<ul>
<li><code>${changePassword}</code>: la nueva contraseña.</li>
<li><code>${addEmail}</code>: el email del usuario.</li>
</ul>
<blockquote>
<p><strong>Seguridad:</strong> usa <strong>parámetros preparados</strong> (<code>?</code> o <code>:nombre</code>, según tu librería). No pegues texto directamente en la consulta, o alguien puede hacer una <strong>inyección SQL</strong>.</p>
</blockquote>
<hr>
<h2>5. Resumen rápido</h2>
<ol>
<li>Activar <code>pgcrypto</code> (una vez).</li>
<li>Guardar con <code>crypt(password, gen_salt('bf', 10))</code>.</li>
<li>Comprobar con <code>crypt(password_escrita, password_guardada)</code>.</li>
<li>Usar parámetros preparados.</li>
<li>Coste recomendado: <strong>10 o 12</strong>.</li>
</ol></body></html><!--EndFragment-->
</body>
</html>