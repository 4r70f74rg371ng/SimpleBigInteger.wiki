
We can initial the SimpleBigInteger by decimal number string:
`BigInt* bint = bigint_initial_dec_string("12005678901234567890");`
`char* str = NULL;`
`bigint_print_info(bint);`
`str = bigint_print_return_string(bint);`
`printf("%s\n", str);`
`free(str);`
`bigint_cleanup_pointer(&bint);`

again, we can use negative:
`bint = bigint_initial_dec_string("-12005678901234567890");`
`str = bigint_print_return_string(bint);`
`printf("%s\n", str);`
`free(str);`
`bigint_cleanup_pointer(&bint);`