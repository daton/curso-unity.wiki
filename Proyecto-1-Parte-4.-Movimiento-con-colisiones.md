El código terminado es
```c#

public float velocidad = 6.0f;
	public float gravedad = -9.8f;

	private CharacterController caracter;
	
	void Start() {
		caracter = GetComponent<CharacterController>();
	}
	
	void Update() {
		//transform.Translate(Input.GetAxis("Horizontal") * speed * Time.deltaTime, 0, Input.GetAxis("Vertical") * speed * Time.deltaTime);
		float deltaX = Input.GetAxis("Horizontal") * velocidad;
		float deltaZ = Input.GetAxis("Vertical") * velocidad;
		Vector3 movimiento = new Vector3(deltaX, 0, deltaZ);
		movimiento = Vector3.ClampMagnitude(movimiento, velocidad);

		movimiento.y = gravedad;

		movimiento *= Time.deltaTime;
		movimiento = transform.TransformDirection(movimiento);
		caracter.Move(movimiento);
	}
```