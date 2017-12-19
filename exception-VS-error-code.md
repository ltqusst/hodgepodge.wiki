Exception is used to indicate some "unrecoverable error" condition, 99% of handler will just log/display the error to user.

Error code, on the other hand is far more versatile than exception, for example, many error code returned by Unix system call indicates a valid/possible but non-typical result. these code are supposed to be examined by caller before they proceed with assumption that result is ready to use.

If in your case, the function is versatile in natural (meaning it supposed to give multiple possible results), it should return a versatile result instead of throwing exceptions for non-typical result.

