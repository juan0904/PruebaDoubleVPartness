# PruebaDoubleVPartness
Prueba Tecnica Double V Partness

**Seccion 1**

Problemas Graves en Codigo

-Vulnerable a SQL Injection por concatenar el orderId en la consulta
-Credenciales de base de datos directas en el codigo
-Codigo sin Manejo de errores
-Violación del principio SOLID (La clase hace todo: Acceso a datos, Enviar Emails, Procesar pagos )

Codigo con practicas y principios solid

public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(int orderId);
    Task UpdateStatusAsync(int orderId, string status);
}

public interface IPaymentService
{
    Task<bool> ChargeAsync(decimal amount);
}

public interface IEmailService
{
    Task SendAsync(string to, string subject, string body);
}

public class Order
{
    public int Id { get; set; }
    public decimal Amount { get; set; }
    public string Email { get; set; } 
}

public class OrderProcessor
{
    private readonly IOrderRepository _orderRepository;
    private readonly IPaymentService _paymentService;
    private readonly IEmailService _emailService;

    public OrderProcessor(
        IOrderRepository orderRepository,
        IPaymentService paymentService,
        IEmailService emailService)
    {
        _orderRepository = orderRepository;
        _paymentService = paymentService;
        _emailService = emailService;
    }

    public async Task ProcessOrderAsync(int orderId)
    {
        if (orderId <= 0)
            throw new ArgumentException("El orderId debe ser válido");

        // 1. Obtener la orden
        var order = await _orderRepository.GetByIdAsync(orderId);

        if (order == null)
            throw new Exception("Orden no encontrada");

        // 2. Procesar el pago
        var isPaid = await _paymentService.ChargeAsync(order.Amount);

        if (!isPaid)
            throw new Exception("El pago falló");

        // 3. Actualizar estado
        await _orderRepository.UpdateStatusAsync(order.Id, "PAID");

        // 4. Enviar notificación
        await _emailService.SendAsync(
            order.Email,
            "Pago exitoso",
            "Su orden ha sido pagada."
        );
    }
}


**Seccion 2**

Para aobserber y manejar de manera eficiente el trafico pico en un sistema de ventas de entrada donde cientos y miles de personas entrarian al tiempo lo conveniente seria una arquitectura que en servicios de computo manejara ECS para microservicios expuestos al usuario, con Auto Scalling basado en metricas, esto permite escalar rapidamente sin gestionar servidores. Para tareas como el envio de correos con los pdf se usa Lambdas ya que solo genera costos al momento de ejecutarse y son auto escalables para seguridad y control del trafico se da Api Gateway para la entrada y un WAF para la proteccion del sistema

Microservicios Definidos
- DisponibilidadService
- ReservacionService
- PagosService

Sql vs NoSql

Relacional para datos Criticos como pagos, tickets y usuarios

No relacional para Reservas y sesiones activas

Comunicacion Asincrona

Pago -> AWS SQS -> Lambda del pdf -> S3 -> Lambda Email

El PDF se genera en una Lambda y se almacena en S3. Luego, mediante SQS, se orquesta el envío del correo de forma asíncrona, desacoplando la generación del archivo del envío.


**Seccion 3**

Para resolver fallos en transacciones distribuidas generalmente, se implementa una Saga basada en eventos:

Cada microservicio ejecuta su transacción local y publica un evento. Ante un fallo en el "Servicio de Pagos", se dispara una Transacción Compensatoria en el "Servicio de Inventario" para liberar el asiento.
La "compensación" no es un rollback como tal, sino una operación de negocio inversa que queda registrada en logs.

Para la operabilidad entre ambos servicios, definiria contratos con OpenAPI, uso REST y centralizo seguridad con JWT vía Amazon API Gateway y AWS WAF.Además, aplico versionado y estándares para asegurar APIs consistentes y fáciles de consumir.
