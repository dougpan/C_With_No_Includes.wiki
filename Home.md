**Welcome to the C_With_No_Includes**


`    `unsigned int write(int, const char *, unsigned int);``
    ``void print(const char *);``

    ``int main(void) {``
    
        ``char array[] = "\n\nHello World\n\n";``
    
        ``int len = 0;``
        ``while (array[len] != '\0') {``
            ``len++;``
            ``write(1, &array[len], 1);``
        ``}``
        ``return 0;``
    ``}``
