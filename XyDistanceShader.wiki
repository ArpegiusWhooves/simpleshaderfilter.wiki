#summary Filtr dla odległości miejskiej.

{{{
class XYDistanceShader
{
	public:
		XYDistanceShader(int _color,float fallout = 1);

	protected:
		enum{ backbuf = 1, dir = 0xF };

		struct TArgument {
			TArgument();
			float a;
			float lasta;
		};

		typedef Scanliner<XYDistanceShader> TShaderProcesor;
		friend class Scanliner<XYDistanceShader>;
		friend class ShaderEngine;

		void eachpixel(TArgument *arg, int in, int &out);

	private:
		int lasta;
		int color;
		float dx;
};
}}}