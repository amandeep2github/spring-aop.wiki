Welcome to the spring-aop wiki!

## L1
Get method signature from JoinPoint object
joinPoint.getSignature().getDeclaringType().getDeclaringMethod("methodName", class type...).getParameterAnnotations()

returns 2 d array of Annotations[][]