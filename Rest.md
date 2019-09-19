关于response



`public class ResponseResult<T> {  
    private String msg; 
    private int code; 
    private T data;       
    public String getMsg() {
        return msg;
    }
    public int getCode() {
        return code;
    }  
    public T getData() {
        return data;
    }

    public void setMsg(String msg) {
        this.msg = msg;
    }

    public void setCode(int code) {
        this.code = code;
    }

    public void setData(T data) {
        this.data = data;
    }
}
`
