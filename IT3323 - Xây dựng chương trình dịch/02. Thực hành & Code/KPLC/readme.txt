Câu 1:
- main.c
  + Dòng 42-65: Bỏ kiểm tra argv[2]
  + Dòng 69: Gọi printCodeBuffer()
- reader.c
  + Dòng 17-19: Thêm putchar(currentChar) trong readChar()
- error.c
  + Dòng 56: Thêm "\n\n" trong error()
  + Dòng 62: Thêm "\n\n" trong missingToken()

Câu 2:
- token.h
  + Dòng 11: Sửa KEYWORDS_COUNT từ 20 thành 22
  + Dòng 22: Thêm KW_BREAK, KW_CONTINUE vào TokenType
- token.c
  + Dòng 38-39: Thêm {"BREAK", KW_BREAK}, {"CONTINUE", KW_CONTINUE} vào keywords[]
  + Dòng 94-95: Thêm case KW_BREAK, case KW_CONTINUE vào tokenToString()
- scanner.c
  + Dòng 281-282: Thêm case KW_BREAK, case KW_CONTINUE vào printToken()

Câu 3:
- symtab.h
  + Dòng 174: Thêm void addObject(ObjectNode **objList, Object* obj);
- parser.h
  + Dòng 50-51: Thêm compileBreakSt() và compileContinueSt()
- parser.c
  + Dòng 120-159: Sửa compileVarDecls() dùng ObjectNode* varList
  + Dòng 434-439: Thêm case KW_BREAK, case KW_CONTINUE vào compileStatement()

Câu 4:
- error.h
  + Dòng 41: Thêm ERR_OUT_OF_LOOP vào ErrorCode
- error.c
  + Dòng 11 & 18: Sửa NUM_OF_ERRORS và errors[] từ 29 thành 30
  + Dòng 48: Thêm {ERR_OUT_OF_LOOP, "Lệnh break/continue không nằm trong vòng lặp"}
- parser.c
  + Dòng 131-133: Thêm kiểm tra findObject(varList, currentToken->string)
  + Dòng 625: Thêm LoopContext* currentLoop = NULL;
  + Dòng 726-727 & 733-734: Kiểm tra currentLoop == NULL và gọi error

Câu 5:
- parser.c
  + Dòng 614-640: Thêm InstNode, LoopContext, addLoopInst(), patchLoopInsts()
  + Dòng 642-670: Sửa compileWhileSt()
  + Dòng 672-722: Sửa compileForSt()
  + Dòng 724-736: Sửa compileBreakSt() và compileContinueSt()

