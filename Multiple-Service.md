A "multiple service" is a service implementation type that both implements a service interface, and requests an enumerable of the service interface in its constructor.

For example, If ServiceMulitple implements IService, and requests an IEnumerable<IService> in its constructor, then it is a multiple service.