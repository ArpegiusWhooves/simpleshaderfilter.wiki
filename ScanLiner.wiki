#summary Implementacja skanowania obrazka, "rozprowadzania".
{{{
template<typename TShader>
class Scanliner : public ShaderProcesor
{
	public:
		template<typename CShader> Scanliner(CShader _shader);

		~Scanliner();

		enum TDirection
		{	DOWN = 1
		,	RIGHT = 2
		,	UP = 4
		,	LEFT = 8
		};

		void run(BITMAP* in,BITMAP* out);

	protected:
		void process_downright(BITMAP* in,BITMAP* out);
		void process_topleft(BITMAP* in,BITMAP* out); 
		void process_leftdown(BITMAP* in,BITMAP* out);
		void process_righttop(BITMAP* in,BITMAP* out);

	private:
		TShader shader;
}
}}}