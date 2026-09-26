## Class Detail: CodeGenerator

### Why documented
This class implements a pseudo-random code generation mechanism using a constrained character set (Base62) to ensure the resulting short codes are reliably unique, URL-safe, and easily readable.

### Implementation
- **Algorithm/approach used**: Simple pseudo-random character selection. It iteratively selects a random index within the defined `ALPHABET` length and appends the character at that index to a `StringBuilder`.
 
### Key constants/parameters and why those values:
- `ALPHABET` : Uses Base62 encoding ($\text{A-Z, a-z, 0-9}$). This character set was chosen because it provides a good balance between uniqueness (high entropy) and human readability, while avoiding characters often problematic in URLs (like /, +, or %).

- `Random` instance: A standard Java `Random` object is used for simplicity.

- **Library/primitive chosen deliberately over an obvious alternative**: Using StringBuilder is chosen over string concatenation (+) within the loop to ensure efficient, constant-time creation of the resulting string, which is critical for performance when generating many codes.

- **Concurrency**: The class is inherently stateless. The Random object is local to the generation process (though in a multi-threaded environment, passing a thread-local random instance or using ThreadLocalRandom would be safer practice than relying on a shared instance).

- **Failure Handling**: If provided with an invalid length parameter (though not explicitly checked here), the code will proceed based on the loop count, which is acceptable given the internal reliance on the length parameter passed to the method.

**Example Usage (Conceptual):**
<br>
`String code = generator.generateCode(6); // Generates a 6-character code`