#summary Klasa bazowa dla skanerów filtrów.

{{{
class ShaderProcesor
{
	public:
		virtual ~ShaderProcesor() {};
		virtual void run(BITMAP* in,BITMAP* out) = 0;
	protected:
		friend class ShaderEngine;
	private:
};
}}}